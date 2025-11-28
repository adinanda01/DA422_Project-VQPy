# VQPy: Object-Oriented Video Analytics Framework

VQPy is a Python-based framework designed to make modern video analytics
intuitive, modular, and object-oriented. Rather than expressing video
logic using SQL-like operators, VQPy provides a
**video-object-oriented** programming model where developers define
real-world entities (such as vehicles or people) and directly query
their properties and interactions.

This approach makes complex video pipelines significantly easier to
build, reuse, and extend.

## Project Overview

VQPy enables developers to:

-   Define video objects using Python classes with clear structure.
-   Add computed or learned properties using decorators.
-   Write expressive queries using constraints and output functions.
-   Reuse logic through inheritance and composition.
-   Build multi-stage vision pipelines involving detectors, trackers,
    and classifiers with minimal effort.

VQPy simplifies tasks such as loitering detection, vehicle attribute
filtering, queue analysis, fall detection, people counting, and more.

## Installation & Setup (without Docker)

VQPy works best on **Linux** systems. To install and set up your
environment:

### 1. Create a Conda Environment

``` bash
conda create -n vqpy python=3.8
conda activate vqpy
```

### 2. Install Dependencies and VQPy

``` bash
pip install torch torchvision numpy==1.23.5 cython
pip install 'vqpy @ git+https://github.com/vqpy/vqpy.git'
```

### 3. Verify Installation

``` python
import vqpy
from vqpy import query
```

Successful import means VQPy is installed correctly.

## Example Usage

Below is a minimal demonstration of how objects and queries work in
VQPy.

### 1. Define a Video Object (VObj)

``` python
from vqpy.frontend.vobj import VObjBase, vobj_property

class Vehicle(VObjBase):

    @vobj_property(inputs={"tlbr": 1})
    def velocity(self, tlbr):
        pass

    @vobj_property(inputs={"image": 0})
    def license_plate(self, image):
        pass
```

### 2. Define a Query

``` python
from vqpy.frontend.query import QueryBase

class SpeedTicketing(QueryBase):
    def __init__(self):
        self.speed_limit = 60
        self.vehicle = Vehicle()

    def frame_constraint(self):
        return self.vehicle.velocity > self.speed_limit

    def frame_output(self, frame):
        return (
            self.vehicle.track_id,
            self.vehicle.license_plate
        )
```

### 3. Execute the Query

``` python
import vqpy

executor = vqpy.init(
    video_path="path/to/video.mp4",
    query_obj=SpeedTicketing(),
)

vqpy.run(executor)
```

## Contributors

-   **Aditya Nanda**
-   **Aryan Raj**
-   **Alok Chaudhary**
-   **Utkarsh Yadav**
