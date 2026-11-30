---
title: StepAhead User Guide
---

<!-- Interactive comparison (docs/compare/). Keep this block above the guide when copying UserGuide.md in. -->
<div style="position: relative; width: 100%; padding-bottom: calc(56.25% + 52px); margin-bottom: 0.5rem;">
<iframe src="compare/embed.html" title="Default foot IK vs StepAhead: drag the line to compare" allow="autoplay" style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>

*Drag the line to compare default foot IK with StepAhead. [Open full page](compare/).*
<!-- End of comparison -->

# StepAhead: Predictive Foot Placement

Most foot IK reacts to the ground under the foot. StepAhead bakes where each foot lands next into your animations and moves the swinging foot onto that ground as it steps, so on stairs, slopes and ledges the foot rises or drops in time instead of snapping at contact.

Unreal Engine 5.4 and 5.8, Windows and Linux.

- **Three step setup**
	- bake the animations 
	- add the PredictiveFootPlacement component in your Character Blueprint
	- add the PredictiveFootPlacement node before your leg IK in the Animation Graph
- **Few traces** 
	- each predicted landing location is traced once and reused
- **Works with everything** 
	- blend spaces, montages, layered blends and motion matching blend the predictions with the pose

[Quick start](#quick-start) · [Baking](#baking) · [Component](#component) · [Placing the feet](#placing-the-feet) · [Settings](#settings) · [Functions](#functions) · [Debugging](#debugging) · [Performance](#performance) · [Troubleshooting](#troubleshooting) · [Limitations](#limitations)

## How it works

The editor bakes the predicted feet locations

| Data | Default name | Meaning |
|---|---|---|
| Bone | `nextstep_<foot>` | Where the foot is planted now or lands next |
| Curve | `Planted_<foot>` | 1 planted, 0 in the air |
| Curve | `StepProgress_<foot>` | how far away we are from the next foot placement 0 previous placement, 1 next placement|

At runtime the **Predictive Foot Placement** component traces the ground under the `nextstep_*` bones. The **Predictive Foot Placement** node moves each IK target from the lift-off ground to the landing ground by step progress.

## Quick start

Bake once per skeleton, then set up per character. Names below are the UE5 mannequin.

1. **Bake** turn [Loop](#looping-animations) on for looping anims. In **Tools → StepAhead** add one rule per foot with **Skeletal Mesh** `SKM_Manny`, **Foot Bone Name** `foot_l` or `foot_r` and **Folder** your locomotion folder. Click **Bake Next Steps** and save. **Save to Project Settings** bakes future imports
2. **Component** add **Predictive Foot Placement** to the character. Under **Feet** add `foot_l` → `ik_foot_l` and `foot_r` → `ik_foot_r`. Optional **Pelvis Bone** `pelvis`

   <img src="https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-add.jpg" alt="The Add Component menu with Predictive Foot Placement under StepAhead" width="25%"> <img src="https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-feet-details.jpg" alt="The Feet list with foot_l / ik_foot_l and foot_r / ik_foot_r" width="73%">
 
3. In the AnimGraph add **Predictive Foot Placement** after locomotion, then leg IK to the `ik_foot_*` bones

   ![AnimGraph: Local To Component, Predictive Foot Placement, Leg IK, Component To Local](https://pastedog.github.io/StepAhead/images/predictivefootplacement-animbp-setup.jpg)

4. **Test** on stairs and rubble with `a.StepAhead.Debug.All 1`

Everything else is optional tuning based on your unique setup/game

## Baking

### Rules

**Tools → StepAhead** holds one rule per foot.

| Setting | Meaning |
|---|---|
| Enabled | If this rule needs to be applied |
| Skeletal Mesh | Which Skeletal mesh you want to add the prediction bones to |
| Add To All Compatible Meshes | Also add the prediction bone to other meshes with the same skeleton. |
| Foot Bone Name | Foot to predict |
| Next Step Bone Name | Name of prediction bone, if none auto names it: `nextstep_<foot>` |
| Parent Bone Name | Prediction bone's parent. None = root bone |
| Folder | Which animations from project folder to bake. Empty = all animations |
| Planted / Step Progress Curve Name | If left none sets name to: `Planted_<foot>` / `StepProgress_<foot>` |

![The StepAhead panel with one rule per foot on SKM_Manny](https://pastedog.github.io/StepAhead/images/stepahead-bake-animations-editor.jpg)

*Grey text shows the name used when empty.*

**Bake Next Steps** adds the bone to the meshes and skeleton, then bakes the animations. It asks before overwriting. Every changed asset of the skeleton is marked dirty, so make sure you save if you are happy with the bake.

> Back up or use source control before the first bake. It changes meshes, skeleton and animations.

### Plant detection

| Setting | Default | Meaning |
|---|---|---|
| Height Tolerance | 3 cm | Height above the lowest point still on the floor |
| Max Ankle Height | 20 cm | Higher lowest point = in the air |
| Speed Threshold | 20 cm/s | Fastest horizontal foot speed still planted (increase if not all footplants are found) |
| Min Contact Frames | 2 | Shorter contacts ignored |
| Step Progress Basis | Distance | Progress by horizontal travel or time (usually distance gives the better results) |

Works on in-place, root motion, flat, slopes, stairs and strafes. Feet that never land (jumps) bake the bone to follow the foot.

### Looping animations

The bake reads **Loop** (Asset Details → Animation). Without it the step across the loop point is predicted wrong. Turn it on before baking or rebake after changing it.

![Asset Details of a run cycle with Loop turned on](https://pastedog.github.io/StepAhead/images/animation-asset-setup.jpg)

*Planted curves look like rectangles, step progress look like ramps.*

### Bake on import

**Save to Project Settings** stores the rules in **Project Settings → Plugins → StepAhead**. With **Bake On Import** on, imports and reimports for a matching rule bake/rebake automatically.

![Project Settings, Plugins, StepAhead: Bake On Import and the bake rules](https://pastedog.github.io/StepAhead/images/stepahead-project-settings.jpg)

### Suitable animations

Locomotion with clear plants, each foot planted at least once. Animation speed should match in-game speed (root motion, distance matching or matched play rate), else predictions slide. See [Troubleshooting](#troubleshooting).

## Component

Add one in each character blueprint

- traces a landing spot once and reuses it ([Few traces](#few-traces))
- **Only On Ground** blends out when the character is not on the ground
- **Facing Check** turns off predictions while actively turning
- **Check Reachable** leaves unreachable steps to the animation (could leave foot floating)
- lifts the foot over obstacles between steps up to **Max Step Height**, only beyond the animation's own lift (**Step Terrain**)
- follows moving platforms and lifts

## Placing the feet

A couple of options to update the foot IK bones

### AnimBP node

**Predictive Foot Placement** if you leave the **Predictor** pin empty it finds the owner's foot placement component automagically.

- Place after locomotion before your leg IK
- Uses the given component's settings to calculate foot placement
- Moves each **Target Bone** by added height and tilt and makes **Pelvis Bone** follow the lowest foot to avoid stretch
- IK target bones must follow the feet `ik_foot_*` like standard unreal setup
- **Alpha** blends the effect in or out

![AnimGraph: Local To Component, Predictive Foot Placement, Leg IK, Component To Local](https://pastedog.github.io/StepAhead/images/predictivefootplacement-animbp-setup.jpg)

### Control Rig unit

**Predictive Foot Placement** in **Forward Solve** before leg IK.

- **Import the curves** `Planted_*` and `StepProgress_*` from the skeleton's curve list. Without them every foot stays planted and the unit warns
- **Propagate To Children** moves the targets' children
- Outputs **Valid**, **Offsets** per foot and **Lowest Height** for your own pelvis

![Control Rig: Predictive Foot Placement followed by Full Body IK with the ik_foot bones as effector targets](https://pastedog.github.io/StepAhead/images/predictivefootplacement-controlrig-setup.jpg)

### Blueprint

For custom setups, you can use these blueprint nodes to help you get the desired effect you want

| Node | Use |
|---|---|
| Get Next Step For Placement | Traced landing ground, from the component |
| Update Predictive Foot Placement | Takes a state variable you keep, the next step and the two curves. Returns height and tilt |
| Clamp Foot Offset | Limits the offset |
| Get Tracing Weight | Applied amount 0–1, from the component |
| Weight Foot Offset | Scales the offset by the tracing weight |
| Apply Foot Offset | Moves the target bone |

## Settings

### Next Step

![Next Step settings: Feet with Foot Bone and Target Bone per foot, Mesh and Only On Ground](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-nextstep-details.jpg)

| Setting | Default | Meaning |
|---|---|---|
| Feet | — | **Foot Bone** baked foot, **Target Bone** moved IK bone. If left None follows the bake's naming, **Ankle Height** to the reference pose |
| Mesh | finds the first skeletal mesh in Blueprint | Mesh with the prediction bones |
| Only On Ground | on | Place only while `IsMovingOnGround()` |

### Tracing

![Tracing settings of the Predictive Foot Placement component](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-tracing-details.jpg)

| Setting | Default | Meaning |
|---|---|---|
| Trace Channel | Visibility | Which trace channel you want the traces to run on |
| Trace Up / Down | 50 / 75 cm | Trace range above/below each step prediction location|
| Tracing Enabled | on | Off blends to the animation |
| Only When Rendered | on | Blends out/skip unseen meshes |
| Facing Check | on, 15° / 10° | Off past **Max Angle**, back within **Resume Angle**. **Response** Hold Previous Step or Disable Tracing |
| Trace LOD Override | -1 | Force a Trace LODs entry. -1 = by mesh LOD |
| Tracing Blend In / Out Time | 0.25 s | Blend when tracing turns on or off |

![Facing Check settings: Enabled, Max Angle, Resume Angle, Response](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-facingcheck-details.jpg)

**Trace LODs** one entry per mesh LOD, clamps to last.

![Three Trace LODs entries: Box, Line and Disabled](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-tracing-lod-details.jpg)

| Setting | Meaning |
|---|---|
| Shape | **Box** finds stair edges, **Sphere** highest ground around, **Line** cheapest, **Disabled** none |
| Trace Radius | Sphere radius or box half size |
| Retrace Radius | How far a prediction may move before retracing. 0 = every frame |
| Async Traces | If you want the traces to be async |
| Step Terrain | Predicts terrain between steps. **Obstacle Search** finds each obstacle top (**Max Searches**, **Search Clearance**). **Other Foot** the other foot's plant as the obstacle, no traces. **Under Foot** one trace per frame ahead (**Under Foot Start / End**). **Substeps** evenly spaced (**Substep Count**). **None** |
| Check Reachable | Skip steps the movement can't reach (too low or too high) |
| Check Path | Also sweep the capsule for walls (**Path Radius Scale**) |

### Foot Placement

![Foot Placement settings of the Predictive Foot Placement component](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-footplacement-details.jpg)

| Setting | Default | Meaning |
|---|---|---|
| Apply Height | on | Move targets to ground height |
| Apply Rotation | on, 30° | Tilt to ground up to **Max Align Angle** |
| Blend Time | 0.4 s | Blend for sudden ground changes. 0 = instant, uses inertialized blend for natural movement |
| Foot Offset Limits | 50 / 50 cm | Max move down / up |
| Step Over Apex Range | 20 / 80 % | Where the step-over arc may peak |
| Step Over Max Raise | 2 | Max arc raise from obstacles near the ends, times their height |
| Pelvis Bone | None | Moved down by the lowest foot |
| Hold Step Progress | on | Progress never drops before planting (prevents issues with blending) |

### Terrain and Reachability

![Terrain settings: Flat Angle, Stairs Angle Tolerance, Min Stairs Height](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-terrain-details.jpg)

![Reachability settings: Path Radius Scale, Min Stair Tread Width, Max Stair Steps Look Ahead](https://pastedog.github.io/StepAhead/images/predictivefootplacement-component-reachability-details.jpg)

| Setting | Default | Meaning |
|---|---|---|
| Flat Angle | 3° | Below = level |
| Stairs Angle Tolerance | 10° | Steeper than the slope by this = stairs |
| Min Stairs Height | 5 cm | Min stair step height |
| Min Stair Tread Width | 60 cm | Narrowest tread, to count steps on the way. 0 = off |
| Max Stair Steps Look Ahead | 2 | Max steps counted |

Uses the movement's **Max Step Height** and **Walkable Floor Angle**. Unwalkable ground keeps its height but counts as flat.

## Functions

On the component, category StepAhead.

| Function | Use |
|---|---|
| Set Tracing Enabled | Off and on with blend, e.g. cutscenes |
| Set / Clear Trace LOD Override | Cheaper LOD for background characters, can be used if you want to control LODs yourself instead of using mesh LOD |
| Reset Traces | After a teleport for example |
| Set Mesh | Switch mesh |
| Get Terrain / Get Step Terrain | Flat, slope or stairs with height and angles can be used to blend into matching animation |
| Get Next Step / Get Next Steps | Traced ground under predictions |
| Is Next Step Reachable / Get Next Step Reachability | Reachable and why not |
| Get Placement Target Height / Get Lowest Placement Target Height | Target heights for pelvis or camera |
| Get Tracing Weight | Applied amount 0–1 |
| Is Off Ground, Is Facing Aligned, Get Facing Angle, Is Strafing | Last update state |

## Debugging

![In-game debug view of seven characters walking down slopes: traces, steps, terrain labels, the Foot curves graph and the shared trace stats panel](https://pastedog.github.io/StepAhead/images/stepahead-ingame-debug-example.jpg)

*Seven characters on slopes at 2.5 traces per step.*

Console commands, Debug and Development builds.

| `a.StepAhead.Debug.` | Shows |
|---|---|
| `All 1` | Steps, placement, root and traces |
| `NextStep 1` | Landing step, green |
| `PreviousStep 1` | Lift-off step, blue |
| `Placement 1` | Placed targets, orange, trail length `TrailLength` |
| `Root 1` | Root magenta, component white |
| `Traces 1` | Traces yellow, previous or missed red, normals cyan |
| `Terrain 1` | Step type flat silver, slope green, stairs pink. Terrain white, arc orange |
| `Reachability 1` | Capsule sweeps lavender, blocked red |
| `TraceStats 1` | Queries per second and step, characters per LOD |
| `Curves 1` | Planted green, progress orange, height per foot. `CurvesNext` / `CurvesPrev` / `CurveSeconds` |
| `LogJumps <cm>` | Log height jumps above this |
| `TraceLODOverride <n>` | Force a LOD everywhere. -1 = off |
| `HoldStepProgress <0/1>` | Override Hold Step Progress |

`slomo 0.2` shows single steps. Log category `LogStepAhead`.

## Performance

### Few traces

- A trace is reused until its point moves past **Retrace Radius**. With matched speed the landing spot stays put, so a swing rarely retraces and a plant traces once
- Obstacle Search runs once per step, Other Foot traces nothing
- Reachability runs once per new trace
- Unseen or distant characters trace nothing

`TraceStats` shows your level's numbers.

### Threads

- Async traces by default
- Placement runs on animation worker threads without copying results
- Dedicated servers don't trace
- Insights `-trace=cpu` scopes under `UPredictiveFootPlacementComponent::` and `FNextStepSnapshot::UpdatePlacement`

## Troubleshooting

**Feet don't move** check the mesh has `nextstep_*` bones, animations have the curves and **Feet** names match. `NextStep` draws nothing without data.

**Predictions slide** animation speed doesn't match movement speed, which also costs traces. Use root motion, distance matching or matched play rate. With **Speed Warping** warp the prediction bones too.

**Foot jumps once per cycle** baked with [Loop](#looping-animations) off.

**Traces work, legs don't** node must come before leg IK with **Target Bones** as IK targets.

**Control Rig feet stay planted** [import the curves](#control-rig-unit).

**Foot skips a ledge** probably unreachable. Check `Reachability` or **Max Step Height**.

**Feet revert while turning** Facing Check. Raise **Max Angle** or turn it off.

**Feet drop in custom movement modes** override `IsMovingOnGround()`.

**Feet blend from the old spot after a teleport** call **Reset Traces**.

## Limitations

- Baked locomotion only
- Transition blending between animations can look abrupt on stairs/steps/slopes
- Moving platforms are followed, not predicted, and can lag a frame behind when fast
