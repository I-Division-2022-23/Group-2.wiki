# 2.Conceptual Design and Product Architecture

## 2.1 Establishing Functions

|Sl.No|Functions|
|-----|---------|
|1.|Automatic barrier opens for the crowd|
|2.|As crowd enters in the barricades closes after certain time(fixed)|
|3.|IR sensors detect the crowd coming in|
|4.|Sends input to Arduino|
|5.|Then the motor starts(of conveyor belt)|
|6.|Conveyor belt starts|
|7.|Crowd moves to the other end|
|8.|IR sensors detects the crowd|
|9.|Sends the input to Arduino board|
|10.|Barricade opens for the crowd to move out| 
|11.|Repeat the process|
 

## 2.2 Function Tree

<img src ="https://user-images.githubusercontent.com/120311231/209705940-85fe2f88-246a-4172-987d-d75aad5d4771.jpg?raw=true" width="500">


## 2.3 Functional clustering

<img src ="https://user-images.githubusercontent.com/120311231/209705275-a2ffe07b-d015-47e9-970a-6457eb37976c.jpg?raw=true" width="500">

## 2.4 Sub Systems Identified

1. Automatic barrier unit
1. Crowd handling unit
1. Indication unit


## 2.5Establishing Means- Morphological chart:

|#.|Functions|Mean1|Mean2|Mean3|Mean4|
|--|---------|-----|-----|-----|-----|
| 1.| Motors |Dc motor 12v <img src="https://user-images.githubusercontent.com/120644366/209695499-e8f65451-958d-4b6c-9180-266908ff7729.png" width="200"> |Dc motor 3v <img src="https://user-images.githubusercontent.com/120644366/209696367-c8e65fb4-7964-401e-b6f6-e1ee818c097a.png" width="200"> |Stepper motor <img src="https://user-images.githubusercontent.com/120644366/209696684-6e0126f4-f066-4f05-9c52-14afd4b0dffb.png" width="200"> |Servo motor <img src="https://user-images.githubusercontent.com/120644366/209697243-b4d073c3-a5ba-440e-bc61-df7f2aedcbe0.png" width="200">
| 2.| Arduino |Arduino mega 2560 <img src="https://user-images.githubusercontent.com/120644366/209697436-30207fae-50e3-41db-898d-d1bcf5811be5.png" width="200"> |Arduino uno <img src="https://user-images.githubusercontent.com/120644366/209697628-3f42afbe-0cd1-4d1e-83f7-e337b680d54e.png" width="200"> |Arduino nano <img src="https://user-images.githubusercontent.com/120644366/209697781-5338e317-9f2b-43d5-8273-0f09417a727d.png" width="200"> |Arduino promini <img src="https://user-images.githubusercontent.com/120644366/209697928-bfa05a5b-940e-4939-be07-c6ab1432e9cb.png" width="200"> |
| 3. | Platform |cardboards <img src="https://user-images.githubusercontent.com/120644366/209698268-ae4178df-f1db-412b-841a-c1c0ef1fa5d0.png" width="200"> | Sheets <img src="https://user-images.githubusercontent.com/120644366/209699542-ca6cdf0f-250b-445a-8553-3d8b7b5fc7f9.png" width="200"> |grey hard cardboard <img src="https://user-images.githubusercontent.com/120644366/209700048-ffcf8236-bc20-4b16-8377-980ffa427540.png" width="200"> | plywood <img src="https://user-images.githubusercontent.com/120644366/209700480-187c214e-c8ca-48a1-8c29-be513b9645db.png" width="200"> |
|4.|barrier|![stock-photo-automatic-barrier-gate-security-system-for-building-and-car-entrance-vehicle-barrier-1757137979](https://user-images.githubusercontent.com/120098563/209704159-5f435408-cc37-4dd4-960c-1ce1f9c5b95f.jpg)automatic barrier gate|![traffic-barriers-500x500](https://user-images.githubusercontent.com/120098563/209704301-53e415eb-8e12-47ab-9d1a-878a9820ec75.jpg)traffic barrier|![automatic_barrier](https://user-images.githubusercontent.com/120098563/209704325-5d3cd3dc-3b1d-4c52-bf4c-343c675c300b.jpg)automatic barrier|![bvb-security-product-mifram-001](https://user-images.githubusercontent.com/120098563/209704387-cb7af89a-76cc-41d5-ba0f-04e0495e03b6.jpg)bvb|
|5.|converyor belt|![rubber-conveyor-belt](https://user-images.githubusercontent.com/120098563/209704605-47ff8e0b-84cd-4d7f-96b0-14d2e70213b4.jpg)rubber converyor belt|![flat-belt-conveyor-500x500](https://user-images.githubusercontent.com/120098563/209704629-3b4c0698-85e7-4caf-93f3-5e1dd429c780.png)flat converyor belt|![great-resignation](https://user-images.githubusercontent.com/120098563/209704671-cd64ec77-feb2-4c2d-813a-b33f94eb414f.jpg)traffic converyor belt|![d-white-people-conveyor-belt-renderer-image-search-job-concept-isolated-background-84992826](https://user-images.githubusercontent.com/120098563/209704690-a6b32978-4fdc-4784-b8c0-e8e29577f531.jpg)converyor belt|
| 6. | sensors | IR sensor <img src="https://user-images.githubusercontent.com/120644366/209855706-a17e0665-ef09-4b3b-a953-d96e719d9599.jpg" Width="200"> | ultrasonic sensor <img src="https://user-images.githubusercontent.com/120644366/209856439-a695fe6c-d272-4fa5-8473-d55724587daa.jpg" Width="200"> | proximity sensor <img src="https://user-images.githubusercontent.com/120644366/209895922-789dc7e1-6691-4a63-a48b-13cdcfcdf99a.jpg" Width="200"> | photoelectric sensor <img src="https://user-images.githubusercontent.com/120644366/209896120-c183367a-20a8-4306-b422-05149eaac1e9.JPG" Width="200"> |





## 2.6 Concept Generation

### 2.6.1 Concept 1

<img src ="https://user-images.githubusercontent.com/120098563/209703998-94a3abfc-e02e-49e3-a572-e6564459a5a9.jpg?raw=true" width="500">

### 2.6.2 Concept 2 
<img src="https://user-images.githubusercontent.com/120644366/209824732-b2965623-27a6-43a0-9f56-f0380cc09200.jpg" Width="500">


### 2.6.3 Concept 3

<img src ="https://user-images.githubusercontent.com/120311231/209708966-6a6fb5e9-6ca9-45d0-85ad-2ef92c4db867.jpg?raw=true" width="300">

### 2.6.4 Concpet 4

<img src ="https://user-images.githubusercontent.com/120311231/209709170-f802cbe9-61b1-41d0-b3fd-c8988d1931ec.jpg?raw=true" width="300">



