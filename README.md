# Evolutionary Image Reconstruction: Testing the Limits of GAs

This project explores the **theoretical and practical limits of Genetic Algorithms (GAs)** when applied to high-dimensional problems, specifically the task of reconstructing complex images using a limited set of semi-transparent triangles.

## Technical Strategies

To overcome the inherent inefficiencies of random search, the algorithm employs several advanced optimization strategies:

* **Progressive Resolution Growing**: The process begins at a very low resolution (32x32) to establish basic composition and color masses, incrementally scaling up to 256x256 to refine sharp details.
* **Smart Color Sampling & Background**: The canvas is initialized with the target image's average color. Polygons are seeded with colors sampled directly from the target image pixels at their specific coordinates, eliminating "color guessing."
* **Importance & Edge Mapping**: Using **Canny edge detection** and **Sobel filters**, the algorithm creates a weight map. Errors in high-detail areas (like eyes or contours) are penalized more heavily than errors in flat background areas.
* **Error-Guided Mutation**: The engine identifies the specific coordinates with the highest current error and "teleports" or mutates polygons toward those points to patch defects efficiently.
* **Sigma Re-heating (Simulated Annealing)**: Mutation strength ($sigma$) decays over time to allow for fine-tuning. However, during resolution jumps or stagnation, the system "re-heats" the $sigma$ to encourage new exploration.
* **Dynamic Stagnation Recovery**: If the fitness plateaus for too long, the system automatically injects a new batch of semi-transparent polygons to increase the "genetic capacity" of the individual.

## Performance & Conclusion

While these strategies significantly optimize the search space, this project demonstrates that pure Genetic Algorithms remain computationally expensive for high-fidelity reconstruction. The process is **extremely slow** and requires a high iteration count. For a complex subject like a human face or a pet, it typically requires **more than 50,000 generations** to generate a decent, high-quality result.
