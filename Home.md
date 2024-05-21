# Welcome to the page of LODTest!
## Introduction:

This project was created for an Advanced Tooling school subject, focusing on game optimization techniques. The chosen technique was Level of Detail (LOD), implemented using Unity and C#. LOD involves dynamically adjusting the level of detail in an object based on its distance from the viewer. As objects move farther away, they are rendered with fewer polygons. This LOD technique is meant to improve FPS when a great number of models are used with high polygon counts. For this test, a simple forest environment with self-made tree models was created in Blender. Six variations of a single tree model were created, each with decreasing polygon counts to represent different LOD levels. The project aims to evaluate LOD performance through systematic testing and tracking frames, vertices and polygons per second. Research for this test has been based on the following scientific paper:

Ghulam, M., Gouaich, A., Francillette, Y., & Michel, F. (Year). Level of Detail Based AI Adaptation for Agents in Video Games. Retrieved from https://www.researchgate.net/figure/Basic-concept-of-LoD-An-object-is-simplified-by-different-representations-through_fig3_278797634.

## Test rules:
To ensure consistent testing, the following rules were followed:

- Each test involves 15,000 trees placed at identical locations using a fixed seed.
- Tests last for 60 seconds.
- Each test the camera will follow a predetermined path.
- Every test is repeated thrice for consistency.
- FPS data is recorded to a CSV file throughout each test.
- Background processes are disabled to allocate maximum system resources (including the firewall).
- All tests are conducted on a computer with the following hardware:
  - AOC 34 CU34G2XBK Gaming monitor.
  - Inno3D GeForce RTX 2060 Twin X2 Videocard.
  - 2x Kingston DDR4 HyperX FURY 1x8GB RAM module.
  - AMD Ryzen 7 3700X processor.
  
## Test results:
Please be aware that the graphs displayed will each have their own scale to ensure clarity in tracking FPS, vertices and polygons. Towards the end of this page, a combined graph with uniform scaling will be provided for comparison.

### Low poly test:
The initial test, as per the rules, was conducted three times without using detailed tree models or LOD (Level of Detail) trees. The aim was to see how well the setup could perform under the best-case scenario, even though it might not look as good. Upon inspecting the graph it shows that the FPS, vertices and polygons keep rising. It turned out that the camera starts in a dense area with lots of trees and gradually moves to an area with fewer trees. This suggests that Unity is doing some optimization for distant objects, though not as much as the LOD system this is still something to be aware off.
Another observation you can make is that at the start of the FPS graph, there is a steep increase in FPS. You might expect a corresponding steep decrease in vertices and polygons, but this is not the case. This indicates that the FPS gain at that point is not related to the number of polygons and vertices. Below is the collected data:

![Graph_FPS_LowPoly](https://github.com/Stepup2000/LODTest/assets/57670074/394b3c94-7f32-4522-992a-590e3170c02f)

![Graph_Polygons_LowPoly](https://github.com/Stepup2000/LODTest/assets/57670074/8dcc72a5-6f5b-44dc-9e40-26d27f580448)

![Graph_Vertices_LowPoly](https://github.com/Stepup2000/LODTest/assets/57670074/5e727521-6493-4843-9f55-dde5e4a5ac87)

![LowPolyForest](https://github.com/Stepup2000/LODTest/assets/57670074/fdf65876-bca2-47a5-971e-21cd8d78e918)

### High poly test:
The second test, conducted three times as specified, involved running the setup without LOD trees and using the highest definition tree models available. The purpose was to assess the worst-case scenario in terms of frame rate performance, even though it would visually appear the best. One notable observation is a significant performance drop at the beginning, which was not present in other tests. This could be attributed to the runtime creation of trees: while trees with lower polygon counts might not heavily impact this operation, creating 15,000 trees with high-poly meshes is likely impactful enough to cause a performance dip. This is confirmed by the graphs of the vertices and polygons, where no spike is seen at the start, which you would expect if it was an issue related to vertices and polygons. Below is the collected data:

![Graph_FPS_HighPoly](https://github.com/Stepup2000/LODTest/assets/57670074/48426ea9-c8a5-4a2b-88e9-d2febf3f590b)

![Graph_Polygons_HighPoly](https://github.com/Stepup2000/LODTest/assets/57670074/5d0ce79a-f5af-4d12-a5b0-4fa23283547a)

![Graph_Vertices_HighPoly](https://github.com/Stepup2000/LODTest/assets/57670074/e5e1654d-85c9-451c-a4e9-a8b06f89375d)

![HighPolyForest](https://github.com/Stepup2000/LODTest/assets/57670074/cd5e4b6a-9c0b-401c-8ab2-43ea0cece71d)

### LOD object test:
The third test, conducted three times as specified, involved testing the setup with LOD (Level of Detail) trees. In this setup, objects have the highest definition models when close to the camera, and as they move further away, the model resolution decreases. The purpose was to evaluate the performance with this LOD system for comparison with the other tests. One notable observation is that at the start of the vertices and polygons graphs, there is an increase in polygon and vertex count, but the FPS seems not to change. This indicates that a significant number of vertices and polygons are needed before FPS is hindered. It's clear that this test represents a good middle ground between the previous two tests. A better summary of my findings will be provided in the next paragraph. Below is the collected data:

![Graph_FPS_LOD](https://github.com/Stepup2000/LODTest/assets/57670074/7a519820-c15a-4055-9bac-126b25704f8a)

![Graph_Polygons_LOD](https://github.com/Stepup2000/LODTest/assets/57670074/97b41a65-551e-49e0-b32e-bfcc739b263c)

![Graph_Vertices_LOD](https://github.com/Stepup2000/LODTest/assets/57670074/bb46585b-67f5-417f-8fb0-874a1b730949)

![LODForest](https://github.com/Stepup2000/LODTest/assets/57670074/cbb6130a-3ce9-4837-96a5-6be04b15c2cd)

## Raw data:

![RawData](https://github.com/Stepup2000/LODTest/assets/57670074/a9d67c7c-afec-4790-a03f-da7ab337e320)

## Combined graphs:

![Graph_FPS_Overview](https://github.com/Stepup2000/LODTest/assets/57670074/30819751-31b3-4990-97dc-a5f342fa6ace)

![Graph_Polygons_Overview](https://github.com/Stepup2000/LODTest/assets/57670074/1bcea1e4-dbfc-4607-866a-9a7300683404)

![Graph_Vertices_Overview](https://github.com/Stepup2000/LODTest/assets/57670074/a44fc8c4-8eb1-4910-8a9a-bca7606a2de5)

## Side note:
Before doing the documented tests, it's worth noting that the performance of the LOD (Level of Detail) system was initially lower than using high-definition tree models. This "problem" was because the high-definition models only marginally increased the polygon count compared to the low-definition models.

## Quality comparison: 
To evaluate the quality of the LOD (Level of Detail) system, I used an AI model (ChatGPT 4.0) to analyse three screenshots of the first frame in each test. These screenshots represent the high poly, low poly, and LOD system versions. The analysis was based on the Structural Similarity Index (SSIM), with the high poly screenshot serving as the baseline, representing optimal graphic quality. The results showed that the low poly screenshot achieved an SSIM score of 84.62% compared to the high poly screenshot, while the LOD system screenshot achieved an impressive 98.91% similarity to the high poly screenshot.

It's worth noting that the low poly score is relatively high primarily because certain elements in the scene, such as the sky and ground, remain unchanged across all versions. This results in a higher starting percentage for the low poly score. Despite this, the LOD system's performance is significantly better, with an SSIM score 14.29% higher than the low poly version, demonstrating a substantial improvement in visual quality and closeness to the high poly baseline. 

## Evaluation: 
The average FPS for different tree models showed a clear pattern: LowPoly trees hit 140 FPS, HighPoly struggled at 30 FPS, and LOD trees settled in the middle with 55 FPS. The polygons and vertices seemed to follow this trend but in reverse (a high FPS means fewer polygons and vertices, and vice versa). This hints at a linear relationship between polygon count and performance, adhering to O(N) scaling. Despite their detail differences, each type of tree model consistently demonstrated how visuals affect frame rates.
These tests looked at how using different detail levels in Unity affects performance and their corresponding vertices and polygons. Simple models without detail adjustments worked best for performance but didn't look great. Complex models without detail adjustments hurt performance because they're harder to render. Testing dynamic detail adjustment, where models change based on distance, found a good balance between looks and performance. It keeps the game running smoothly while looking good. Basically, it's about finding the right mix of detail and performance for smooth gameplay, especially in busy game worlds.

Before adding a LOD (Level of Detail) system, it's important to test if it's actually helpful or if it's too much work for the performance it saves. LODs are more useful in super-realistic games than in simpler ones. So, consider if it's worth the effort to make extra models for it. 

## Additional resources:
To understand how LOD functions in Unity, these tutorials were followed to get a general idea of the workflow and methods involved. While these tutorials weren't implemented step by step, they helped understanding the underlying concepts and approaches used.

- Ned Makes Games. Level of Detail in Unity Using LODGroups, Dithering, and Crossfade! [Video]. YouTube. https://www.youtube.com/watch?v=-mE4qreuqJY
- Codecodile. LOD Setup in 2 Minutes [Video]. YouTube. https://www.youtube.com/watch?v=R4fufKdbb-k
- Omogonix. How to Use LOD Groups in Unity [Video]. YouTube. https://www.youtube.com/watch?v=sRZJ0eu1dEQ&t=336s
