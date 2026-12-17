---
title: "Teaching a Vision-Language Model to Control a Robot Arm Through Python"
draft: false
date: 2026-12-15T17:00:00.000Z
description: "Fine-tuning Qwen3.5-9B on simulated Python control traces raised unseen manipulation success from 0/28 to 22/28 in simulation and from 0/15 to 11/15 across five unseen everyday objects on the real arm."
preview_video: "paired-h1-battery.mp4"
preview_poster: "paired-h1-battery.jpg"
---

*Code: [halo (`omx_vlm/`)](https://github.com/RevanthGundala/halo/tree/sim-faults-v1/omx_vlm) (teacher, data builder, training & evaluation) · [omx-training](https://github.com/RevanthGundala/omx-training) (robot control)*

In [my last post](/posts/sim-cotrain-act/), I co-trained ACT on MuJoCo sim data and reached 82% success on a single task: picking up one pill bottle and setting it on a woven hot pad. But ACT only does the task it was trained on, and every new task needs new demonstrations. With recent advances in agentic manipulation policies, I wanted to see whether a vision-language model (VLM) could control the robot arm directly instead.

There are two main ways to have a vision-language model control a robot. One is to output actions directly, token by token, as in [RT-2](https://arxiv.org/abs/2307.15818). The other is to write code that drives the robot, as in [Code as Policies](https://arxiv.org/abs/2209.07753). This post takes the second route, using a persistent Python REPL inspired by [On Agentic Manipulation Policies](https://arxiv.org/abs/2611.09892) (AMP), where an agent observes, runs code, and moves the arm in a loop.

I post-trained Qwen3.5-9B on data collected in simulation, mixed with real-world pointing examples and general image questions so it keeps its everyday vision skills. Across 28 unseen simulation episodes, success rose from 0/28 to 22/28. Across 15 trials on the physical arm with five unseen everyday objects, success rose from 0/15 to 11/15.

## Controlling the arm through a Python shell

At each turn, the model sees two images from the calibrated cameras: an overhead view of the table and a wrist camera beside the jaws. It also receives a one-line text readout of the fingertip pose and gripper state, plus two tools: run_python and finish.

The Python environment persists across turns and exposes a small robot helper:

- robot.query_xy(u, v, label) converts a point the model picks in the overhead image into a position on the table and remembers it under a name.
- robot.goto(x, y, z) moves the fingertip to a position, using inverse kinematics to find a pose the arm can reach.
- robot.descend_until_contact(x, y, z_start) lowers the arm until it touches the table or an object.
- robot.gripper(opening) opens or closes the jaws.
- robot.park() lifts the arm out of the overhead camera's view so the model can see the table clearly before finishing.

Qwen3.5-9B already writes valid Python and points to objects in photos. Even zero-shot, with a description of the tools and the camera axes in its prompt, it failed every episode.

{{< img src="base-fail-h1-turn1.jpg" alt="Overhead simulation view at the start of a simulation episode: the arm with a red pill bottle under its open jaws and a yellow sticky note pad to the right" caption="Zero-shot base model, a simulation episode, turn 1. The readout said the arm was not holding anything, yet the model wrote: \"The pill bottle is already in the gripper (as seen in Image 1 and 2).\" On turn 2 it skipped the grasp and called robot.move_to at pitch=90, hitting unreachable: pitch 90 cannot reach this point (joint_limit). It never recovered and hit the 20-turn limit." >}}

## Training Data

Each training example is one round of the loop described above: the model sees the camera images, writes some Python, and gets the result back (or, for the photo data, answers one question about an image). The examples come from three sources:

1. **Simulation (64%)**, the core of the data. A hand-written teacher program solves each task in MuJoCo using the exact object positions, writing the same Python commands the model must learn, and the model imitates its successful runs from the camera images alone. The simulation injects real-arm problems (sagging, missed grasps, slips, wrong “holding” readings, wrist camera dropouts) that the teacher recovers from, so the data includes recoveries, not only clean runs.
2. **Real photos with pointing requests (14%)**, written in the same query_xy format the model uses on the arm. All the simulated images are rendered, so these keep the model good at pointing to things on a real camera image.
3. **General image questions (22%)**, such as “what is on the table?” or “is the cup left of the plate?”. These are there so the model keeps its everyday vision skills while it learns the arm.

{{< imgtabs >}}
{{< imgtab title="Simulation" srcs="data-sim-top.jpg data-sim-wrist.jpg" alt="Simulated top camera view and wrist camera view of the arm holding a green cube over a hot pad" caption="Simulation example, turn 11 of “Move the green cube onto the hot pad”. Left: top camera. Right: wrist camera. The model sees both and writes the next Python command." >}}
{{< imgtab title="Real photos with pointing" srcs="data-pointing.jpg" alt="Two real photos side by side: a kitchen counter with a pan and a towel, and a cluttered room with a red box around a small object" caption="Pointing example: real photos where the model must point at the target outlined in red." >}}
{{< imgtab title="General image questions" srcs="data-general-vqa.jpg" alt="A street corner with a traffic light propped up on a brick base next to a Keep Right sign" caption="General question example: “What unusual material is being used to prop up the traffic signal?” Answer: brick." >}}
{{< /imgtabs >}}

## Checking what the model kept

Training a model on one narrow job can make it forget things it already knew. To make sure that didn't happen here, I tested the model before and after fine-tuning on public benchmarks: pointing at objects in photos, judging where things are relative to each other, judging which object is closer, and general picture questions.

{{< svgfig src="retention-benchmarks.svg" caption="Public benchmark scores for Qwen3.5-9B before and after fine-tuning." >}}

The model kept most of what it knew. Pointing rose slightly (49.3% to 51.5%, 377 questions) and general picture questions held roughly steady (MMStar 66.5% to 65.5%, 200 questions). It got worse at spatial relations (88.1% to 80.4%, 143 questions, about 11 more wrong) and relative depth (89.5% to 83.9%, 124 questions, about 7 more wrong). These are single runs on small test sets, so differences of a point or two are within noise, but the spatial and depth drops are larger than that and are a real cost of learning the arm.

## Evaluating in simulation

I held out 28 simulated episodes that the model never trains on. They inject the same physical faults as training, such as the arm sagging under load, missed grasps, objects slipping mid-carry, and the wrist camera cutting out. The base model passed 0/28 episodes. The fine-tuned model passed 22/28 (78.6%).

One episode: "Move the charger brick to the left of the sticky note pad."

{{< video src="sim-paired-move-left.mp4" poster="sim-paired-move-left.jpg" caption="The fine-tuned model misses twice, resets, then places the brick in 11 turns. The base model uses all 20 turns without finishing. Sped up, and showing one frame per turn instead of the full video." >}}

{{< svgfig src="sim-task-breakdown.svg" caption="Per-task scores on the unseen simulation episodes (four layouts each). The three directional tasks (left, right and behind) scored 11/12 together." >}}

| Model (28 unseen sim episodes) | Pass rate | Mean turns | Completion tokens / ep |
|---|---|---|---|
| Zero-shot base Qwen3.5-9B | 0/28 (0.0%) | 18.39 | 9,608 |
| Final fine-tuned version | 22/28 (78.6%) | 6.25 | 1,204 |

The fine-tuned model got the job done in far fewer turns, where a turn is one round of looking at the cameras and writing code. It also wrote much less text along the way: it picked a plan and acted, while the base model talked itself in circles and ran out of turns.

## Real-robot results

On the physical arm, the fine-tuned model passed 11 of 15 trials, going 9/9 on the three compact items (the battery pack, bottle cap, and charger brick) in two to three turns per episode. I ran the untrained Qwen3.5-9B on the same 15 trials with the same instructions and starting positions, and it passed none (0/15).

{{< svgfig src="real-arm-by-task.svg" caption="Real-arm results by task (unseen everyday objects, three trials each) for the zero-shot base model and the fine-tuned model." >}}

{{< videotabs >}}
{{< videotab title="Battery pack onto the pad" src="paired-h1-battery.mp4" poster="paired-h1-battery.jpg" caption="Paired real-arm rollout (place the small battery pack on top of the hot pad), played at 6x speed. Top: the fine-tuned model centers the battery pack on the pad in 3 turns. Bottom: zero-shot base drops it on the black table outside the hot pad rim in 5 turns and calls finish (an error I only caught when auditing the overhead final frame afterward)." >}}
{{< videotab title="Bottle cap to the left" src="paired-h2-cap.mp4" poster="paired-h2-cap.jpg" caption="Paired real-arm rollout (move the green bottle cap to the left of the sticky note pad), played at 8x speed. Top: the fine-tuned model places the cap cleanly to the left (+y) in 3 turns. Bottom: zero-shot base hits the 12-turn limit without completing the placement." >}}
{{< videotab title="Sponge edge cases" src="real-v4-edge-cases.mp4" poster="real-v4-edge-cases.jpg" caption="Two generalization tests on the fine-tuned model at 3x speed. Top: places the sponge behind the sticky note pad and calls finish autonomously across 5 turns even after the wrist camera drops out on turns 3 through 5. Bottom: picks up only the sponge and places it on the hot pad while ignoring the green bottle cap." >}}
{{< /videotabs >}}

All four real-arm failures were on the wide, wavy sponge: the model picked the right object, but the overhead camera sees the table at an angle, so clicking the top of the 2.5 cm sponge put the target 10 to 15 mm off and the jaws closed on empty air. Because the model learned by copying a scripted teacher, it re-clicked nearly the same point on retry instead of adjusting from the wrist camera.

{{< video src="sponge-miss.mp4" poster="sponge-miss.jpg" caption="A failed sponge trial, sped up 6x (overhead camera on the left, wrist camera on the right). The model ignores the bottle cap and goes for the sponge, but the jaws close just in front of it on empty air." >}}

## Conclusion

Comparing this result with [the ACT baseline](/posts/sim-cotrain-act/) makes the tradeoff clear. ACT runs closed-loop at 30 Hz and handles one object smoothly, yet needs real demonstrations for every new task. Driving the same 5-DOF arm through a Python shell with a fine-tuned 9B vision-language model is slow, at 2 to 10 seconds per turn over a remote GPU, and stays brittle to planar camera parallax on wide, irregular items. In exchange, 8,313 training rows (simulated traces, pointing examples and general image questions) transferred zero-shot to five unseen everyday objects with zero real-robot demonstrations.

## Appendix: training hyperparameters

I trained with [Halo](https://whitecircle.com/halo/competition) on one H200 GPU on Modal.

| Setting | Value |
|---|---|
| Base model | Qwen3.5-9B |
| LoRA rank / alpha | 16 / 32 |
| Layers adapted | Text decoder only (attention and MLP layers) |
| Epochs | 1 |
| Learning rate | 3e-5, cosine schedule |
| Warmup | 20 steps |
| Effective batch size | 16 (1 per device, 16 gradient accumulation steps) |
| Maximum sequence length | 16,384 tokens |
| Optimizer steps | 520 (87 minutes) |
