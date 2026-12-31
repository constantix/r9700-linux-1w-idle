# R9700 loaded-idle patches

These are the local Linux changes from the kernel that reported about 1 W idle SoC power on the R9700 while a model was resident.

Base for the VFCT and DF-Cstate patches: Linux master `05441d697f7f9a927264f4058cbbc6a03dfcac9d` (`7.4.0-rc1`).

Two different 1 W results are involved. After sleep and wake, the DF-Cstate allow brought firmware-reported SoC power back to about 1 W instead of leaving it around 15 W. That is a real resume fix, not a diagnostic: suspend disallows DF C-state, and the stock resume path never sends the matching allow. The patch log still says "runtime test" because the match is limited to device `1002:7551`. With a model resident, GFXOFF was also required: the same DF-Cstate allow without that GFXOFF change left the cards around 11–13 W.

| Commit | What it changes | Result |
| --- | --- | --- |
| VFCT initial PCI bus | Select the VBIOS entry using the bus number captured when the device was discovered | Fixes wrong VBIOS selection after PCI bus renumbering (Already in Linux Kernel 7.5+) |
| GFX12 compute-idle GFXOFF | Do not keep GFX12 from entering GFXOFF just because a compute context is idle | This is the change that produced about 1 W loaded idle, but the card doesn't stay in this state (Already in Linux Kernel 7.4+) |
| DF-Cstate allow after BACO | After a successful BACO runtime resume, allow DF C-state again on AMD device `1002:7551` | Restores the low post-resume state. Suspend disallows DF C-state and stock resume never allows it again |
| PCIe resume retrain | If a link resumes slower than its Target Link Speed, request a retrain | Recovers a Gen 1 link. It is not the 1 W fix |
| Allow gfx12 switch upstream runtime D3 | Disable `quirk_amd_gfx12_swus_no_d3` / `quirk_amd_gfx12_swus_suspend` on `[1002:1478]` rev `2.4–2.5` (opt-in override) | Avoids ~7–8 W idle per R9700 from keeping the upstream port in `D0`. Trade-off: skips AMD's workaround for L1-exit PHY lock hangs (which I never experienced on these cards) |
| Runtime-PM wake for fbcon / `amdgpu.runpm=-2` | Acquire runtime-PM ref before `fb_helper->lock` in `drm_fbdev_helper.c` (`restore`, `dpms`, `pan_display`), and skip `drm_kms_helper_hotplug_event()` during `adev->in_runpm` in `amdgpu_dm.c` | Fixes `fbcon_unblank()` deadlock when waking a connected display GPU out of `D3hot` under `amdgpu.runpm=-2` (~20 W saved on a display-attached R9700 with `FB_BLANK_POWERDOWN`) |
| Keep powerdown blank on fbdev restore | In `__drm_fb_helper_restore_fbdev_mode_unlocked()`, skip the active-mode commit when `info->blank == FB_BLANK_POWERDOWN` | `amdgpu_device_resume()` fires a hotplug event at the end of every runtime resume (the `dm_resume()` copy is already skipped by 0006), and the fbdev restore/set_par path then re-commits an active mode despite `fb0/blank=4`. DPMS stays On with an active CRTC, which blocks runtime suspend (`amdgpu_runtime_idle_check_display()` returns `-EBUSY` for any active CRTC), so the display GPU3 never re-suspends after its first compute wake (~18-41 W instead of ~1-8 W). Keypress unblank still works: `fb_blank(FB_BLANK_UNBLANK)` commits DPMS On itself |
| Stop fbcon cursor blink while blanked | In `fb_flashcursor()`, return without drawing or rearming when `info->blank != FB_BLANK_UNBLANK`; in `fbcon_unblank()`, resync with `fb_blank(FB_BLANK_UNBLANK)` when only the fb is blanked | If VT and fbcon blank states desync, `do_blank_screen()` can early-return without deleting the cursor work. The ~204 ms blink then commits fbdev damage forever (each commit marks `last_busy`), so the display GPU never runtime-suspends despite DPMS off (~10-20 W). Unblank and keypress wake re-arm the cursor normally |
| Skip CEC attach during runtime resume | In `amdgpu_dm_update_connector_after_detect()`, skip `drm_dp_cec_attach()` while `adev->in_runpm` | `drm_dp_cec_attach()` synchronously registers the CEC adapter as a child of the GPU; device attach then calls `pm_runtime_get_sync()` on the GPU while it is still `RPM_RESUMING`, self-deadlocking runtime resume. Skipping defers CEC attach to the next normal detection; display output unaffected, no-op without CEC. Hang fix, not a power saving |

The GFXOFF behavior is already present in the base commit above, so that patch is the earlier change and is not meant to be applied again on top of this master snapshot. Patches `0001`, `0003`, and `0004` apply to that snapshot; `0005` applies to later `origin/master` kernels (e.g. `a79543c10`, 7.5 merge window) that include `quirk_amd_gfx12_swus_suspend`. Patch `0006` fixes the `fbcon_unblank()` / `console_callback` deadlock when using `amdgpu.runpm=-2` with a connected display (`FB_BLANK_POWERDOWN` via `consoleblank` + `setterm --powersave powerdown --powerdown 0`).

These readings are firmware-reported SoC power, not wall power.

## Why the retrain might be needed

On this board, Slot #2's CPU-to-switch link can wake from GPU runtime sleep at 2.5 GT/s x8 even though its Target Link Speed is still 32 GT/s x8. Linux is not capping the speed. The link is up, there is often no AER error, and the bandwidth interrupt only records the new speed. It does not retrain. A D3hot resume also does not take the D3cold power-up path that would retrain a bridge. The working idea is that hardware retrains itself on wake and can land at Gen 1 while software never asks again.

A manual Retrain Link write brought that port back to 32 GT/s. This patch does the same check from the kernel: after resume, if the link is up but slower than its target, retrain toward that target. It does not stop the drop. It recovers it. On the running kernel the request ran 100 times with no logged failure, and the link was back at 32 GT/s afterward. That shows recovery is being requested, not that the hardware cause is fixed.

## Unloaded idle on ASUS R9700

With the model unloaded, [an optional runtime PM rule](docs/asus-r9700-runtime-pm.md) let two compute-only ASUS R9700s enter D3hot and stop their fans on stock CachyOS. This is separate from loaded-idle power management.

## Related: Broadcom PEX880xx PCIe switch idle power

If your R9700s sit behind a Broadcom PEX880xx PCIe Gen 4 switch (e.g., PEX88096), see [pex880xx-linux-idle](https://github.com/constantix/pex880xx-linux-idle) for the udev rule that allows the switch upstream port and parent Root Port to runtime-suspend to `D3hot` when idle.
