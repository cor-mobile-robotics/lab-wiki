**Read this section completely before entering the flight arena or powering the drone.** These rules apply to every real-world test, regardless of controller, trajectory, or flight duration. They are not optional and must not be skipped under time pressure.

### Safety nets and arena

1. **All flight tests must be performed inside the safety nets.** The nets must be **completely closed off** before any takeoff. Do not begin a flight with a partially open net, or a gap at the floor.
2. **No person may be inside the safety nets during a test.** The only exception is the brief moment required to place or remove the drone, during which the drone must be **disarmed and powered down**, with the pilot (`ros_pilot`) **disabled**.
3. **Before every takeoff, visually confirm that no one is inside the net** and that the net is fully closed. Do not rely on others to check this for you.

### Powering and launching the drone

4. **Do not launch `roslaunch agiros mrl_room_quadrotor_onboard.launch` while entering the flight arena.** Start the onboard launch only when you are outside the net and the drone is in its final position, and keep the pilot (`ros_pilot`) **disabled** until you are ready to fly. This prevents accidental arming or rotor spin-up while a person is near the drone.
5. **Any testing on the drone outside the net must be performed with the propellers removed.** This includes motor direction checks, ESC tests, sensor checks, and any powered-on debugging. Only install props immediately before a flight inside the net.
6. **After any propeller removal or replacement, verify that all props are tightened** before the next flight. A loose prop at high RPM is a serious hazard.
7. **Confirm that all motion capture markers on the drone are well attached** before every flight. A loose or missing marker will corrupt the Vicon pose estimate and can cause the drone to behave unpredictably on takeoff.

### Battery safety

8. **Battery voltage must not fall below 14 V at any point during flight or on the bench.** Monitor the voltage on the **Flight setup GUI** before takeoff and during flight. If the voltage approaches 14 V, land immediately and replace the battery.
9. Use only fully charged, undamaged batteries. Inspect the battery connector and leads for damage before every flight.
10. **Charge batteries in the battery cabinet. Never leave batteries charging overnight or unattended.**

### State estimation checks (before takeoff)

11. **Perform a visual check of the quadrotor state estimates on the GUI before every takeoff.** Specifically, confirm that:
    - the **position** estimate is stable and does not diverge,
    - the **orientation** estimate matches the drone's real orientation (yaw, pitch, roll),
    - moving the drone gently by hand produces a corresponding change in the GUI.

    If the estimate diverges, jumps, or is inconsistent with the real motion, **do not take off**. The Vicon calibration or the estimator is wrong, and the controller will command incorrect corrections.

### Kill switch

12. **A hardware kill switch is installed at the drone arena.** Every person testing the drone **must** use it: connect the kill switch to your laptop in use before starting any real-world test.
13. The kill switch is an alternative to the Red `OFF` button on the GUI, it does not disable `ros_pilot`. 
14. The kill switch must be **within reach of the pilot** at all times during flight, and the pilot must keep one hand free to use it.

### Lone working

15. **Do not use the lab alone after 18:00.** Real-flight testing requires at least one other person present who can assist in an emergency (power cut, fire, injury, or a runaway drone).

### Fire and emergency response

16. **If the drone catches fire or begins smoking:** do not attempt to immediately pick it up or move it by hand. Carefully place the drone into the **blue drum containing sand**, cover it, and move away. Immediately inform the **engineer, technician, or any staff member present** in the lab. Do not leave the fire unattended.
17. Know the location of the blue sand drum, the fire extinguisher, and the emergency power cutoff **before** you start flying. If you cannot locate them, ask a staff member before proceeding.

### Pre-flight checklist (quick reference)

- [ ] Safety net fully closed; nobody inside
- [ ] Props tight and undamaged
- [ ] Mocap markers well attached
- [ ] Battery voltage ≥ 14 V (check on Flight setup GUI)
- [ ] Onboard launch started only after leaving the arena, with `ros_pilot` disabled until ready
- [ ] Position and orientation estimates verified in GUI and consistent with real motion
- [ ] Kill switch connected to the laptop
- [ ] At least one other person present (no lone work after 18:00)
- [ ] Blue sand drum and extinguisher location known