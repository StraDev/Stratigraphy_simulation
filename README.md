# Stratigraphy Simulation

## Introduction

This program simulates stratigraphic processes through interactive 3D models. Users can interact with the models by applying different geological processes and defining their own parameters for each process.

Each lithological unit is represented by a different colour, similar to those used on geological maps. Models can be created step by step through a series of geological processes, including deposition, erosion, uplift, and folding, as shown in the figure below:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/99826605/164767921-c775d6d4-92f0-4b3a-a5cb-33e4d656457a.png">

Users can also customise the models by choosing their own colours to represent different stratigraphic units. It is possible to create models representing real-world geology using geological maps and cross-sections as references.

The following example shows a model created to represent the geology of Cheddar, UK. The geological map and cross-section were obtained from the British Geological Survey (BGS) website:

https://webapps.bgs.ac.uk/data/maps/maps.cfc?method=viewRecord&mapId=11249

<img width="700" alt="image" src="https://user-images.githubusercontent.com/99826605/164770394-d1101fb5-e9c1-49e0-8847-c0621766c88d.png">

## Example

This example demonstrates how a 3D model can be constructed step by step and how the parameters for each geological process are defined.

The code used in this example can be found in the notebook `Stratigraphysim_model_building_github.ipynb`.

Interactive versions of the models shown in this example are available [here](https://github.com/StraDev/Stratigraphy_simulation/tree/main/Interactive_plots). Please note that the models cannot be viewed directly in a web browser and must be downloaded before they can be opened.

### 1. Deposition

Thickness of units = [3, 2, 2, 2, 1, 3, 2]

```python
deposition_thickness = [3, 2, 2, 2, 1, 3, 2]

for thickness in deposition_thickness:
    deposition.coordinates(thickness=thickness)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164347200-1e6995c4-c643-4c0a-a9c6-f9dff9c8e9c7.png">

### 2. Uplift

Dip direction = 180°, dip angle = 40°

```python
ulangle, ulbearing = 40, 180

uplift.coordinates(ulangle, ulbearing)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164352569-b6aa3304-eaea-4fc9-9fc4-0017d6d8fe24.png">

### 3. Folding

Compression direction = E–W, fold type = anticline, wavelength = 6

```python
fdir, cline, flength = 'x', 'a', 6

folding.coordinates(fdir, cline, flength)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164355558-63b3ceb3-483d-4dca-a8fb-a5a6bed56222.png">

### 4. Erosion

Surface height = 4

```python
uplim = 4

erosion.coordinates(uplim)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164356684-2b9e1f75-0795-403d-b6a0-9c81554e362b.png">

### 5. Deposition

Thickness of units = [1, 3, 1, 2, 1]

```python
deposition_thickness = [1, 3, 1, 2, 1]

for thickness in deposition_thickness:
    deposition.coordinates(thickness)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164356811-1f55c536-c4fc-485f-bc24-d0687b732405.png">

### 6. Uplift

Dip direction = 292°, dip angle = 40°

```python
ulangle, ulbearing = 40, 292

uplift.coordinates(ulangle, ulbearing)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164356997-9f122be2-0b36-487a-9ae2-f6a01088b15f.png">

### 7. Erosion

Surface height = 4

```python
uplim = 4

erosion.coordinates(uplim)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164357072-c005f21f-f69f-4ff3-8f69-13c02610d854.png">

### 8. Faulting

Strike = 90°, dip = 30°, displacement = 2.8

```python
strike, dip, disp = 99, 30, 2.8

faulting.coordinates()

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164357139-c9998b86-f47a-46b7-99a0-40f440c98ed4.png">

### 9. Erosion

Surface height = 4

```python
uplim = 4

erosion.coordinates(uplim)

plot.plot()
```

<img width="393" alt="image" src="https://user-images.githubusercontent.com/99826605/164357187-bf39b22f-fa64-4442-acde-0da389a4593f.png">
