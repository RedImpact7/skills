# Animation

Start from good clips (motion capture or hand-keyed) and layer procedural corrections on top. Check the licence of any clip or model.

Update order each frame: state and input, base clip blend, inertialization, additive layers, warping, IK, physics blend. IK comes after everything that moves the body, otherwise contacts drift.

## Run and sprint
- **Gait**: a real stride cycle of contact, down, passing and up. Advance its phase by distance travelled, not by time.
- **Foot locking**: during contact, pin the foot's world position and solve the leg with two-bone IK. Release with a short blend, or when the leg overstretches.
- **Counter-rotation**: twist shoulders against hips, spread across the spine, with arms opposite to legs.
- **Overlapping action**: hair, cloth, tails and feathers follow late through damped springs, each link later than the last.
- **Additive lean**: tilt into turns by lateral acceleration, and forward or back with speed changes.
- **Stride warping**: lengthen or shorten the step to match actual speed, lowering the pelvis to suit. Do not only speed up the clip.

## Jump
- **Anticipation**: a brief crouch. For instant controls, start the physics at once and show the crouch in the pose.
- **Hang time**: reduce gravity near the apex and increase it when falling. Walking off a ledge must enter the fall state.
- **Landing recovery**: bend knees and drop the pelvis in proportion to impact speed, then recover. Let movement cancel it.

## Tricks
- **Motion warping**: adjust root motion over a window so key moments hit the actual ledge, rail or target.
- **Surface normal alignment**: raycast the surface and turn the character's up vector smoothly to its normal for slopes and wall runs. Apply gravity and movement in that frame.
- **Hand IK**: find the contact point, then place palm and fingers there, blending in before contact and out after.

## Fight
- **Inertialization**: on a transition, record the pose and velocity offset from the new clip and decay it to zero, instead of cross-fading two clips.
- **Kinetic chain**: start strikes at the foot, then hips, torso, shoulder, elbow and hand, each peaking slightly after the last.
- **Active ragdoll**: physical bodies follow the animated pose through joint motors. On a hit, weaken the motors near the impact, then restore them.

## Check
Play in slow motion from the side. Feet must not slide, hands must meet surfaces, and no pose may pop between moves. Vehicles and non-humanoids use the same ideas: suspension for landing recovery, body roll for lean.
