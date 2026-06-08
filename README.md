# CycleGAN Paper Replication

This repository contains a hands-on replication of the original CycleGAN paper, implemented as part of my B.Tech learning journey. The current focus is the Yosemite season transfer task, specifically **summer to winter** translation, and the same pipeline will later be extended to other unpaired image translation tasks, including experiments with the **CelebA** dataset.

The code and notebook follow the original paper closely: the **architectures are kept faithful to the paper**, the **losses are the standard CycleGAN losses**, and the current training run has been completed for **10 epochs so far**. Further training is planned, so the checkpoints and sample outputs in this repository represent an early but working stage of the project.

## What is implemented

- Unpaired image-to-image translation using CycleGAN.
- Yosemite summer <-> winter translation as the first completed task.
- Paper-faithful generator and discriminator designs.
- Saved model checkpoints and generated samples for inspection.
- A clean path for future experiments on CelebA and other domain-transfer problems.

## Core losses

CycleGAN is driven by a small but important set of losses, and those are the ones used here:

- **Adversarial loss**: makes translated images look realistic in the target domain.
- **Cycle-consistency loss**: enforces that translating there and back reconstructs the input.
- **Identity loss**: helps preserve color and structure when the input already belongs to the target domain.

Even though the loss set is compact, it is the combination of these losses that makes CycleGAN stable for unpaired translation.

## Architecture

The implementation follows the original paper’s design:

- **Two generators** for bidirectional translation: one for `summer -> winter` and one for `winter -> summer`.
- **Two PatchGAN discriminators** to judge realism in each domain.
- The same overall CycleGAN training recipe used in the paper, with the current run trained for **10 epochs**.

The checkpoints are saved in `CYCLEGAN/models/` and the generated examples are stored in the prediction folders inside `CYCLEGAN/`.

## Dataset layout

The current experiment uses the Yosemite summer/winter dataset:

- `CYCLEGAN/data/pytorch-CycleGAN-and-pix2pix/datasets/summer2winter_yosemite/testA/` for one domain.
- `CYCLEGAN/data/pytorch-CycleGAN-and-pix2pix/datasets/summer2winter_yosemite/testB/` for the other domain.

The repository also contains `CYCLEGAN/data/img_align_celeba/` for the next stage of experiments.

## Visual results

### Sample Yosemite test images

<table>
	<tr>
		<td align="center">
			<img src="data/pytorch-CycleGAN-and-pix2pix/datasets/summer2winter_yosemite/testA/2010-09-07%2012_23_20.jpg" alt="Yosemite testA sample" width="320" /><br/>
			Summer domain sample (`testA`)
		</td>
		<td align="center">
			<img src="data/pytorch-CycleGAN-and-pix2pix/datasets/summer2winter_yosemite/testB/2010-09-17%2020_48_41.jpg" alt="Yosemite testB sample" width="320" /><br/>
			Winter domain sample (`testB`)
		</td>
	</tr>
</table>

### Yosemite originals and `saved_test-imgs`

These samples show the original Yosemite images alongside the converted outputs stored in `saved_test-imgs`.

<table>
	<tr>
		<th>Original image</th>
		<th>Converted output in `saved_test-imgs`</th>
	</tr>
	<tr>
		<td><img src="data/pytorch-CycleGAN-and-pix2pix/datasets/summer2winter_yosemite/testA/2010-09-07%2012_23_20.jpg" alt="Original Yosemite summer sample" width="320" /></td>
		<td><img src="saved_test-imgs/010-09-17%2020_48_41.-converted.jpg" alt="Converted output from Yosemite test folders" width="320" /></td>
	</tr>
	<tr>
		<td><img src="data/pytorch-CycleGAN-and-pix2pix/datasets/summer2winter_yosemite/testB/2010-09-17%2020_48_41.jpg" alt="Original Yosemite winter sample" width="320" /></td>
		<td><img src="saved_test-imgs/007-05-02%2001_07_01.-converted.jpg" alt="Converted output from Yosemite test folders 2" width="320" /></td>
	</tr>
</table>

### Root `test/` images and `saved_pred_imgs`

These samples use the root `test/` folder and the corresponding converted outputs stored in `saved_pred_imgs`. The examples below intentionally use the `images` and `download` prefixed files that are not part of the Yosemite dataset itself.

<table>
	<tr>
		<th>Original image from root `test/`</th>
		<th>Converted output in `saved_pred_imgs`</th>
	</tr>
	<tr>
		<td><img src="test/summer/images.jpg" alt="Original root test summer sample" width="320" /></td>
		<td><img src="saved_pred_imgs/images-sumtowin_converted.jpg" alt="Converted root test summer sample" width="320" /></td>
	</tr>
	<tr>
		<td><img src="test/winter/download.jpg" alt="Original root test winter sample" width="320" /></td>
		<td><img src="saved_pred_imgs/download-wintosum_converted.jpg" alt="Converted root test winter sample" width="320" /></td>
	</tr>
	<tr>
		<td><img src="test/summer/images%20(1).jpg" alt="Original root test summer sample 2" width="320" /></td>
		<td><img src="saved_pred_imgs/images%20(1)-sumtowin_converted.jpg" alt="Converted root test summer sample 2" width="320" /></td>
	</tr>
	<tr>
		<td><img src="test/winter/download%20(1).jpg" alt="Original root test winter sample 2" width="320" /></td>
		<td><img src="saved_pred_imgs/download%20(1)-wintosum_converted.jpg" alt="Converted root test winter sample 2" width="320" /></td>
	</tr>
</table>

## Current status

- Yosemite summer-to-winter translation is working.
- Training has reached **10 epochs** so far.
- Model checkpoints and generated outputs are already being saved.
- The next goal is to keep training longer and extend the same framework to CelebA and other related tasks.

## Why this project matters

Paper replication at B.Tech level is uncommon when it is done carefully, from scratch, and without leaning on external shortcuts. This project is a documented attempt to reproduce a real research paper faithfully, understand the training dynamics, and keep the implementation open for future extensions.

## Folder guide

- `CYCLEGAN/` contains the main CycleGAN notebooks, data, models, and generated outputs.

## Next steps

- Continue training beyond 10 epochs.
- Compare outputs after longer training.
- Extend the same implementation to CelebA-based translation experiments.
- Add quantitative evaluation notes once the training run is further along.
