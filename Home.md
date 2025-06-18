# Modeling Spectroradiometric Measurements of Oral Mucosal Autofluorescence

## Joyce E. Farrell, Xi Mou, Brian A. Wandell
## Stanford University

## Abstract
This study explores the potential of quantitative autofluorescence imaging (AFI) as an objective tool for monitoring the health of oral mucosal tissue. Our approach involves acquiring spectroradiometric measurements of tissue fluorescence and utilizing a model to understand the fluorophores influencing these measurements, including the impact of blood attenuation. We acquired fluorescence measurements from the dorsal tongue and inner lip of healthy human volunteers, subsequently fitting the model to these data to estimate individual fluorophore contributions and the optical density of the blood. Our dataset and model, which are freely shared in an open repository, aim to advance the development of quantitative, non-invasive diagnostic imaging systems for monitoring oral health, ultimately facilitating the detection and characterization of oral mucosal tissue abnormalities.

The full paper is available at ...

## Computational
This repository depends on [ISETCam](https://github.com/ISET/isetcam/wiki) and [isetfluorescence](https://github.com/ISET/isetfluorescence/wiki). To run this code, please download those repositories and this one (oe_tongue_lip). Place them on your path. 

The figures are pasted below.  To see the script we used to create the figures, click on the link on the figure number. 

## Figures

![image](https://github.com/user-attachments/assets/f664e6bf-cf8f-4ac1-968b-d7339ce37b81)

[Figure 1](https://htmlpreview.github.io/?https://github.com/ISET/oe_tongue_lip/blob/main/figures/oeFigure1_LightCalibration.html).  A, B: Geometry and filters for the light measurement. These panels depict the measurement of the excitation lights. The nominal wavelengths for the lights are 405 nm, 415 nm, and 450 nm, but their actual peak wavelengths are 408 nm, 416 nm, and 444 nm, respectively. To minimize unwanted long-wavelength light, the excitation lights pass through a 450 nm short-pass filter. The graph in panel B displays the spectral radiance of these excitation lights on a logarithmic scale.  C, D: Geometry and filters for the oral cavity measurement. These panels show the setup for measuring light from the oral cavity. This arrangement is similar to the light measurement setup, but a 475 nm long-pass filter is positioned in front of the spectroradiometer. The graph in panel D shows the spectral fluorescence emitted from the dorsal tongue when illuminated with a 415 nm excitation light, also on a logarithmic scale. Note that the measured wavelength range for fluorescence is 500-700 nm, and the fluorescence signal is approximately four orders of magnitude lower than the peak radiance of the excitation light. The 475 nm long-pass filter is crucial for blocking reflected excitation light, which enables the long exposure time needed to detect the weak fluorescent signal.


Figure 2.



