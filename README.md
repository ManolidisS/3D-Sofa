# A free-exit motion for the three-dimensional moving sofa problem

Spyridon Manolidis · Preliminary result for independent review

[Research note](Sofa-Research-Note.pdf) · [First-turn poses](best-turn.csv) · [Verification package](Sofa-Verification.zip) · [Motion viewer](Sofa-Motion.html)

Starting from [Alexis Fimeyer’s first turn](https://github.com/AlexisFimeyer/three-dimensional-moving-sofa-public), this project optimises translations and rotations and uses congruent turns in a unit-square corridor with clear middle length four. I proposed the trajectory-first search and directed the project. OpenAI Codex implemented and ran the search, applied the verifier and drafted the note. Independent review is welcome.

At resolution 16384 the regular component contains 392,745,528 prisms with computed volume 1.929199177894. Boundary and interior refinements bring this to approximately 1.929388580466. This comparison with [Fimeyer’s paper](https://zenodo.org/records/24589775) concerns explicit solids and depends on floating-point enclosure checks. It is not a DeepMind benchmark score.

## Replication

Unzip Sofa-Verification.zip and follow its README. Start with bash replay.sh quick on Linux. For review of the main result, see stream.cpp and the short replication target in the README. Download the HTML to view the motion offline.

## Search

Extract initial-search.zip separately. With NumPy 2.5.5 and SciPy 1.18.1, compile rays.cpp and run search.py using the commands below in a working copy. The trial129.csv candidate seeds the [extended search](sofa-extended-search.zip). The selected path is run2_574.csv. Use the archived best-turn.csv for verification because search results may vary by platform.

    g++ -O3 -march=native -shared -fPIC rays.cpp -o rays.so
    OPENBLAS_NUM_THREADS=1 python search.py

Motion data adapted from [Fimeyer](https://zenodo.org/records/24589775) and [Shane Fan](https://doi.org/10.5281/zenodo.24541432) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The interior poses and final lift were modified.
