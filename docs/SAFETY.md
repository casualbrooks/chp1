
# Safety & Public Demo Checklist (Humanoid)

- Dual e-stop (wired + wireless); verify before operation.
- Power budget & thermal limits validated for each platform.
- Force/velocity caps exposed as ROS params; unit tests enforce.
- Proxemics: enforce safe interaction distances and approach angles.
- Consent prompts before recording/touch; default face blurring.
- Handler requirements: spotter per robot; clear perimeter.
- QuirkPolicy never runs inside motion/force loops.
- Play-dead/neutral pose on estop or major fault.
