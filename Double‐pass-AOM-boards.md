# High-level Description 

These boards are meant to be fiber-in, fiber-out boards. Light from a laser is coupled onto the board over a polarization maintaining fiber. The board serves to switch (10 ns timing) and frequency shift (~300-400 MHz, typ.) the light for ion trap experiments. There is additionally a few percent pickoff for the wavemeter near the input collimator. There are ordinarily two double-passed outputs on all existing boards (for delivery to two traps, or at least two output fibers) and an additional unshifted output on some boards for far-detuned or "precooling" light.

<img src="https://github.com/user-attachments/assets/a23e1f0c-0631-4451-8841-9400d6773ff1" alt="image" width="300" height="auto">

# Alignment Procedure

Couple light from the laser into a polarization maintaining fiber. Refer to Toptica's FiberDock manual for the coupling procedure. Use the fiber you'd like to keep attached to the AOM board's input.

<img src="https://github.com/user-attachments/assets/b2782e73-1bd5-4c97-802f-d20448427fd9" alt="image" width="300" height="auto">

## Collimators

Secure collimators to collimator holders as shown. Leave enough space for the rotating collar to reach the end of it's range.

<img src="https://github.com/user-attachments/assets/16ce7dba-a176-4acb-ba25-2b7ce4d56872" alt="image" width="300" height="auto">

Orient the flat edge of the collimator as shown. The polarization of light for maximum diffraction efficiency through the AOMs is *usually* parallel with the plane of the board. 

<img src="https://github.com/user-attachments/assets/3b578e65-9a11-4d3e-ac39-811713c0f4ca" alt="image" width="300" height="auto">

Refer to the AOM's datasheet when in doubt.

<img src="https://github.com/user-attachments/assets/9fe98ad0-691a-4253-8e21-e244a9e082c5" alt="image" width="300" height="auto">

Aim the light out of the collimator onto a sheet of paper, ideally as far away as possible, and try to minimize the size of the spot. This will collimate the light out of the collimator. Do the same with all other collimators to be used on the board (this makes fiber coupling easier).

<img src="https://github.com/user-attachments/assets/c3f22604-749e-46ac-ad67-0d40f4a4165e" alt="image" width="300" height="auto">

Secure the collimator holder onto the base of the AOM board as shown.

<img src="https://github.com/user-attachments/assets/2185c14c-6439-48f8-8c8f-a1b61ca71715" alt="image" width="300" height="auto">

## Coarse alignment

We assume you all have mirrors glued to mounts and in place (with or without dowel pins). We also assume lenses, retroreflectors, and beamsplitters have been mounted on the board. This is therefore an alignment and not an assembly guide.

### Wavemeter port

Get the beam roughty centered on the bandpass and the output coupling mirror. Rotate the output coupling mirror such that the beam exits through the center of the exit aperture where the collimator will go. It is not necessary to align the wavemeter pickoff yet -- the alignment of downstream components is insensitive to the orientation of the bandpass. Return to this at the very end. 

<img src="https://github.com/user-attachments/assets/5ce8cc8c-d267-4b80-b083-ee6590e1a000" alt="image" width="300" height="auto">

<img src="https://github.com/user-attachments/assets/e86ae60c-40e2-444e-b85e-ab6e586221fc" alt="image" width="300" height="auto">

### Double pass

Get the beam roughly parallel with the long edge of the board (in the horizontal plane) using the two input coupling mirrors. Mark a card with two lines corresponding to the vertical limits of the AOM aperture. 

![image](https://github.com/user-attachments/assets/787a36a4-fd63-4d34-9d36-a69992e2c3b5)

The beam should pass over the center of the vertical half-mirror and angle down such that it passes through the (vertical) center of the AOM aperture. Try not to angle it too hard.

<img src="https://github.com/user-attachments/assets/22743d2f-0594-479a-a928-b681b2c1be93" alt="image" width="300" height="auto">\
<img src="https://github.com/user-attachments/assets/4391851b-d7f1-4255-9c52-4d7c7d7236e3" alt="image" width="300" height="auto">

Now steer the beam horizontally such that it gets past the horizontal pickoff mirror. 

<img src="https://github.com/user-attachments/assets/f6cc3ff0-6647-4063-a902-2e34937fee3d" alt="image" width="300" height="auto">

Center the cateye lens on the beam. Ensure the cateye holder is clamped such that the cateye is level with the board. 

<img src="https://github.com/user-attachments/assets/effbb56e-89a9-4ef4-b94e-0f90276259ac" alt="image" width="300" height="auto">

Verify by inspection that the beam follows the path shown below. 

![image](https://github.com/user-attachments/assets/77b352ea-5d8b-40f7-b158-b527d9b55507)

Crucially, the retroreflected beam should be *symmetrically* offset in the vertical direction, and in the horizontal direction identical to the incident beam. The last mirror's horizontal/vertical adjustment + the retroreflector's horizontal/vertical adjustment can be used to walk the beam into the requisite path. 

<img src="https://github.com/user-attachments/assets/b44e74c6-6e9e-4171-b963-41448f9ba8a5" alt="image" width="300" height="auto">

This is most important at the cateye lens.

<img src="https://github.com/user-attachments/assets/9916fb7f-2e14-4213-9ec2-b2275bf63bfb" alt="image" width="300" height="auto">

Verify that the retroreflected beam is collimated by measuring the spot a large distance away from the cateye lens. It may be necessary to translate the cateye along it's track (relative to the cateye lens) to get the retroreflected beam collimated.

<img src="https://github.com/user-attachments/assets/67672d97-3acd-4dd7-92a5-cc8c337ec7c6" alt="image" width="300" height="auto">

The retroreflection is the trickiest part of the alignment and hence the setup described gets you almost where you need to be.

## AOM alignment

Place the AOM on the board such that the beam enters near the rf input (such that the beam samples the largest amplitude of the acoustic wave induced by the PZT) and rotate the second input coupling mirror such that the zeroth order is only barely picked off.

<img src="https://github.com/user-attachments/assets/16fb980d-546a-4682-b2a2-0df8467d67ce" alt="image" width="300" height="auto">

Use a power about half that specified in the datasheet to drive the AOM. Use an rf powermeter to be sure. 

![image](https://github.com/user-attachments/assets/8259fc9a-9bcf-47f1-bd15-df4cdd40ff37)

With the drive frequency set to the AOM's center frequency, adjust the angle of the AOM relative to the beam to satisfy the Bragg condition. If you've followed the procedure carefully, many orders of diffraction should be immediately visible. 

https://github.com/user-attachments/assets/6f126bc7-5180-4a73-ae3a-6a3d62a86d1f

Maximize diffraction into the first order (in this case it is to the left of the zeroth order). We recommend keeping the rf power low during alignment, however it is important to compare the observed diffraction efficiency at maximum rf power to the datasheet. At maximum efficiency, a diffraction pattern (either a hole or a vertical stripe pattern) is visible on the carrier. This indicates that the AOM is diffracting well. Note that the optical power into the diffracted orders will increase with rf power into the AOM and then decrease past an optimum (near the rf power listed in the AOM's datasheet). Avoid driving the AOM past the optimum rf power.\

Ensure that the AOM diffracts well across the frequency range listed in the datasheet. If not, it can be necessary to fine adjust using the input couplers. Ensure that the diffracted beam does not clip at the lowest and highest diffraction angles (i.e. the lowest and highest rf frequencies). Once this first pass is aligned and behaving according to the datasheet, it is appropriate to move on to the second pass.

## Second pass

Essentially the same procedure as that outlined above for the undiffracted beam is followed to get the second pass to ``follow" the first pass. It should be easy to get diffraction into the second order but careful adjustment of the movable cateye mirror and the cateye is required to have this happen over the entire bandwidth of the AOM. In particular, the retroreflected beam can only be fiber coupled well across the entire bandwidth if it follows the incident beam nearly perfectly. A few tips to help:

1) Ensure that the beam is following the diagram shown above at every alignment iteration.\\

2) Do a scan over ~8 frequencies across the bandwidth to observe the beam paths simultaneously at all drive frequencies. Check that the input and retroreflected beam(s) are pairwise matched up over the entire path from the vertical pickoff to the cateye. 
\\

3) At the end of iterations, if you are close but struggling to reach spec at the very ends, adjust the last input coupler to maximize power into the second order. This is not advised initially because you can end up misaligning the first pass while aligning the second.\\



