# ASUS R9700: runtime suspend between inference sessions

The [udev rule](../udev/99-asus-r9700-runtime-pm.rules) sets `power/control=auto` on amdgpu devices `1002:7551` with ASUS subsystem `1043:0626`. This permits runtime suspend; it does not force sleep, change PWM limits or require a VBIOS flash. It applies to **all** matching cards, including any driving a display. Only compute-only cards were tested, with the desktop on an integrated GPU.

## Try it first

Stop the inference server and release the model. Pausing the container alone left both GPUs awake. Find the PCI addresses with `lspci -Dnnk -d 1002:7551` and verify the subsystem and driver. Substitute your address below and repeat for each card. Note the original setting for rollback.

```sh
gpu=/sys/bus/pci/devices/0000:03:00.0
grep . "$gpu"/power/control
echo auto | sudo tee "$gpu/power/control"
```

After a few seconds, check without querying GPU sensors, which can wake the card:

```sh
grep . "$gpu"/power/runtime_status "$gpu/power_state"
```

Look for `suspended` and `D3hot`. Start inference, check that the GPU wakes (`active`, `D0`), and monitor temperatures and fan restart under load. Stop the server and check for suspension again. Verify fan stop physically; a zero tachometer reading alone is inconclusive.

## Persist or undo

From the repository root, after a successful trial:

```sh
sudo install -m 0644 udev/99-asus-r9700-runtime-pm.rules /etc/udev/rules.d/
sudo udevadm control --reload
```

Reloading does not change existing devices. The rule runs on PCI add/bind. Check `power/control` again after boot: a local tuning service on the test host wrote `on` after udev ran. Such services should restore the previous policy after tuning.

To undo, remove the installed rule, reload udev and restore each card's original policy (`on` here):

```sh
sudo rm /etc/udev/rules.d/99-asus-r9700-runtime-pm.rules
sudo udevadm control --reload
echo on | sudo tee "$gpu/power/control"
```

## Observations on two ASUS R9700s

- CachyOS `7.4.0-6-cachyos`, VBIOS `115-G287BP00-100`: both cards entered D3hot within eight seconds of enabling auto with the server stopped. Fans physically stopped (previously about 2,080 RPM at the 30% minimum). Radiance woke both cards, loaded about 31.8 GiB per GPU and generated tokens. Both fans restarted around 2,070 RPM. Both GPUs suspended again after shutdown.
- With patch 0003, both cards logged `DF-Cstate runtime test: allow succeeded`. With the model **resident**, four samples over 20 seconds at 0% utilization showed 5–6 W per GPU via `power1_average`, versus 13 W in an earlier stock run. These are separate runs, not a controlled comparison or wall-power measurements. The loaded test used `power/control=on`; this is not a saving attributed to the udev rule. Sustained inference also worked on the patched kernel.
