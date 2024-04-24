# Welcome to the page of LODTest!
## Introduction:

This project was made for a school subject called Advanced tooling. We had to choose a game optimization technique and I chose for LOD's (level of detail).
For this project I chose to use the game engine Unity with the coding language c#. Now to have a proper environment to test LOD's I made a simple forest with self created tree models in Blender. I created one tree model, but created 6 versions of it, each with less and less polygons. I will record the average frame rate over a period of time and the camera object will move on a set path to ensure that the LOD system actually has to do something. 

## Test rules:
Before I started testing lets lay some ground rules to ensure consistent testing with the least amount of possible outside influences on the test.

- Each test will have exactly 15000 trees in the exact same spot (this is achieved my spawning in all the trees randomly through code, but using a set seed will ensure in the same consolation every test. The number of 15000 is chosen to make the program heavy and the data more consistent, if the computer isn't working hard the data gets way more bumpy).
- Each test will be 60 seconds long. 
- Each test the camera will follow a set path.
- Each test will be performed 3 times, to ensure the data is consistent and the test was not an edge case.
- Each test the current fps will be written to a CSV file for the full duration, then the scripts gets shut off. This way the data is 100% pure and consistent over all the tests. 
- Every background program will be shut off including the firewall. This way all the resources of the computer will be used for the application and will not be "stolen" away by another program.
- Every test is performed on the same computer with the following specs. 
  - AOC 34 CU34G2XBK Gaming monitor.
  - Inno3D GeForce RTX 2060 Twin X2 Videocard.
  - 2x Kingston DDR4 HyperX FURY 1x8GB RAM module.
  - AMD Ryzen 7 3700X processor.
  
## Test results:
Alright now the ground rules have been set lets get to the test results.

### Low poly test:
The First test (As stated in the rules performed 3 times) was to test the setup with no LOD trees and have all tree objects with the LEAST high definition model available. The purpose of this test was to see how much the setup runs in the best case scenario performace wise. (It should look the worst, but perform the best). Underneath is the data:

![LowPolyFPSChart](https://github.com/Stepup2000/LODTest/assets/57670074/1d093333-4b89-4b09-9a49-3c571bbb7496)

![LowPolyForest](https://github.com/Stepup2000/LODTest/assets/57670074/b6b0bdbb-5c74-4ce2-a662-7fc2adaa95f7)

### High poly test:
The Second test (As stated in the rules performed 3 times) was to test the setup with no LOD trees yet and have all the tree objects have the most high definition model available. The purpose of this test was to see how much the setup runs in the worst case scenario frame rate wise. (It should look the best, but perform the worst). Underneath is the data:

![HighPolyFPSChart](https://github.com/Stepup2000/LODTest/assets/57670074/04281880-7a26-4a1e-9650-8a45b8dc0c8a)

![HighPolyForest](https://github.com/Stepup2000/LODTest/assets/57670074/4b62a90b-1590-4a12-ba66-0109c76a89ce)

### LOD object test:
The Third test (As stated in the rules performed 3 times) was to test the setup with LOD trees. So the objects should ahve the highest definition models when close to the camera, and the further away the model gets, the lower resolution the model becomes. The purpose of this test was to see what the performance was with this LOD system sow e can compare it to the other tests. Later on I will even compare them visually. Underneath is the data:

![LODFPSChart](https://github.com/Stepup2000/LODTest/assets/57670074/419e6b5d-aa3a-44af-9424-16d52cdce59b)

![LODForest](https://github.com/Stepup2000/LODTest/assets/57670074/55de4866-2e11-4550-9487-26ec1ba19838)

Now that all tests are performed here is an overview of all the data together:

## Raw data:

![DataPicture](https://github.com/Stepup2000/LODTest/assets/57670074/685d0cd2-2cca-40e8-86c2-12fc45d59321)

## Combined graphs:

![AvarageFPSChart](https://github.com/Stepup2000/LODTest/assets/57670074/857fbe56-d323-4156-9a9d-473bf8d60495)
