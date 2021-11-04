# Schedule

## Location

The course will be given on the campus of the University of Oslo from the 14th to the 25th of March 2022. We will use seminar room 2269 "Python" in Ole Johan Dahl's building where the Department of Informatics is located.


## Schedule

The course is scheduled from Monday 14 March to Friday 25 March 2022.

Lecturers [indicated with initials] are listed on the [[people]] page.

The schedule below is very preliminary.


## Week 1

### Monday 14 March 2022

09.00-10.00 Introduction to the course [AA]

10.15-12.00 Computer Arithmetic [DS]
* [Hands-on](https://logic.ly/)
* Materials available on Google Drive

12.00-13.00 Break

13.00-15.30 Computer Architecture [DS]


### Tuesday 15 March 2022

09.00-12.00 High performance scientific computing [DS]

12.00-1700 Break


### Wednesday 16 March 2022

09.00-11.00 Introduction to sequencing, mapping and assembly [TR]

11.15-12.00 Bioinformatics workflows [AS]
* Introduction to bioinformatics tools and workflows; Overview of variant calling; Hands on; Parallelization of bioinformatics tools

12.00-13.00 Break

13.00-14.00 Bioinformatics workflows (continued) [AS]
* Information available in the Google Drive folder (In _Course Material_ -> _Bioinformatics - Variant Calling (AS)_ -> _Hands-on pipeline_ Refer to pages 1-3)


### Thursday 17 March 2022

09.00-12.00 Introduction to parallel programming [TR]

12.00-13.00 Break

13.00-14.45 [Parallel programming with R](https://github.com/torognes/inf9380/tree/master/parallel-R) [BHM]


### Friday 18 March 2022

* Before class on Friday, please go through steps 1 and 2 in the instructions here: https://github.com/torognes/inf9380/blob/master/cloud/elasticluster_part1.md
* If you have any problems, please contact @maikenp on Mattermost!
* Material can be found here: https://github.com/torognes/inf9380/tree/master/cloud

09.00-12.00 Cloud computing - Intro and setting up and using Elasticluster [MP]
* [Introduction](https://github.com/torognes/inf9380/blob/master/cloud/cloud_computing_part1_intro.pdf)
* [Elasticluster](https://github.com/torognes/inf9380/blob/master/cloud/cloud_computing_part2_elasticluster.pdf)
* [Hands-on prep](https://github.com/torognes/inf9380/blob/master/cloud/elasticluster_part1.md)
* [Hands-on create a cluster](https://github.com/torognes/inf9380/blob/master/cloud/elasticluster_part2.md)

12.00-13.00 Break

13.00-15.00 Cloud computing (continued) - Grid computing [MP]
* [Computing grids](https://github.com/torognes/inf9380/blob/master/cloud/cloud_computing_part3_grid.pdf)
* [Hands-on grid](https://github.com/torognes/inf9380/blob/master/cloud/elasticluster_part3.md)


## Week 2

### Monday 21 March 2022

09.00-12.00 HPC programming - Introduction [OWS]

* Introduction to HPC programming
* Materials available on [GitHub](https://github.com/torognes/inf9380/tree/master/hpc-programming) and in the Google Drive folder "INF9380/Course material/Parallel programming - SIMD/OpenMP/MPI".

12.00-13.00 Break

13.00-14.30 HPC programming (continued) - Single instruction Multiple Data (SIMD) [OWS]


### Tuesday 22 March 2022

09.00-12.00 HPC programming (continued) - OpenMP [OWS]

12.00-13.00 Break

13.00-15.00 HPC Programming (continued) - MPI [OWS]

15.15-17.00 Bioinformatics workflows (continued) [AS]


### Wednesday 23 March 2022

09.00-12.00 Code and data management with version control [LCT]
* [Lecture presentation](https://github.com/leondutoit/git-for-research/blob/master/vcs-git-intro.pdf)
* [Materials](https://github.com/leondutoit/git-for-research)
* [Practical session](https://github.com/leondutoit/git-for-research/blob/master/course.md)

12.00-13.00 Break

13.00-15.00 Performance efficiency analysis [OWS]
* Material available on Google Drive in folder "INF9380/Course material/Performance efficiency analysis"

15.15-17.00 Containers and Docker [AA]
* [Containers and Docker](https://github.com/abdulrahmanazab/docker-training-neic)
* [Docker containers](https://github.com/abdulrahmanazab/docker-training-neic/blob/research-bazaar-2020/docker.md)

### Thursday 24 March 2022
09.00-12.00 Parallel programming with Python [DS]
* [Material](https://github.com/torognes/inf9380/tree/master/python-in-hpc) ([older version with full-size slides](https://github.com/torognes/inf9380/tree/spring2018/python-in-hpc/lectures))

Topics:

* NumPy intro
* Vectorized operations & broadcasting
* Advanced indexing, I/O, and misc utilities
* Visualisation with Python
* Introduction to MPI
* Mpi4py (Minimal to be handled in more detail by the MPI guys)
* Multiprocessing, i.e. process-based "threading"
* C-extensions

12.00-13.00 Break

13.00-17.00 Parallel programming with Python (Continued) [DS]


### Friday 25 March 2022

09.00-11.00 Job management in Slurm [SR]
* [Course material](https://sabryr.github.io/hpc-intro-new/)
* If you are on **Windows** please install [gitforwindows](https://gitforwindows.org/) . 
* [Installation help video](https://www.youtube.com/watch?v=339AEqk9c-8)

11.15-13.30 Singularity containers [AA]
* [Singularity 101](https://github.com/abdulrahmanazab/docker-training-neic/blob/research-bazaar-2020/singularity.md)
  * Singularity basics [15:00 Playlist](https://www.youtube.com/watch?v=wGJnkRmW5iU&list=PL052H4iYGzysewYEelldGPOgKRJkxd5zp)
* [Singularity Tutorial](https://github.com/ArangoGutierrez/Singularity-tutorial)
* Singularity with MPI
  * [Hands-on](https://github.com/abdulrahmanazab/docker-training-neic/blob/research-bazaar-2020/singularity-openmpi.md)
  * [Video tutorial 07:49](https://www.youtube.com/watch?v=0jMj2-AdNRI)

13.30-14.30 Break

14.30-15.30 Slurm workflows [AA]
* [Materials](https://github.com/abdulrahmanazab/sdag)
* Read the description
* Solve the exercises 
  * Simple: example 1 and 2
  * Advanced: chip-seq-workflow 

15.45-16.15 Containerised Bioinformatics tools [AA & AS]
* Bioinformatics workflow with Docker [singularity] containers - demo
* Live demo
* Information available in the Google Drive folder (In _Course Material_ -> _Bioinformatics - Variant Calling (AS)_ -> _Hands-on pipeline_ Refer to pages 3 - 4)
* Recorded session available in the Google Drive folder

16.30-17.00 Course evaluation

* Please fill out the evaluation form on the link provided in the email and on Mattermost. Thanks!
