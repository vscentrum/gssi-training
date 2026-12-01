# Getting Scientific Software Installed - 2026

The Getting Scientific Software Installed training (or GSSI in short) is
jointly organised by the HPC support teams of the institutions that are part
of the [Vlaams Supercomputer Centrum](https://www.vscentrum.be/).

For more information, see [the documentation pages](https://vscentrum.github.io/gssi-training).

## Description

Getting the software that is required to run your scientific workloads
installed on a supercomputer can be a daunting task. There is a wide variety
of tools and techniques to consider, and the best option depends on various
factors including which software you need, which system(s) you want to use,
which programming language(s) the software is implemented in, etc. In this
training session, VSC staff will briefly present and demo various
well-established tools and techniques for getting scientific software installed.

After this session, researchers will be able to select the right tool for
their use case and efficiently get started with installing the software
required for their scientific workloads.

This training session is aimed at beginner/intermediate HPC users who want to
get started with installing scientific software on a supercomputer.

- Basic knowledge of how to work on the VSC clusters (logging in, submitting
  jobs, file management) is a prerequisite.
- To get a taste for what is offered in the GSSI training, have a look at the
  slides and recordings from 2025 at
  [https://vscentrum.github.io/gssi-training/2025](https://vscentrum.github.io/gssi-training/2025)
- To prepare for the session, it can be useful to already go through the
  [Scientific Software](https://docs.vscentrum.be/compute/software/index.html)
  section on the VSC Documentation pages.
- Users looking for in-depth information on a single tool/technique might be
  better off following specific training sessions. See the
  [VSC Training page](https://www.vscentrum.be/vsctraining) for other training
  sessions offered by VSC.

## Practical details

The 2026 GSSI session takes place on **Wed 14 Oct 2026 between 09:00 and 17:00**.
The venue address is:

Belpaire - 03.Z.02 (3rd floor)<br>
Marie-Elisabeth Belpaire building (close to Brussels-North train station)<br>
Simon Bolivarlaan 17<br>
1000 Brussel

It is highly recommended to attend this event in-person. The session before
noon can also be joined online (via Microsoft Teams), but the afternoon
hands-on session (see the [schedule](#schedule) below) can *only* be followed
on site. In both cases, attendance is free of charge, but
**registration via [this form](https://event.ugent.be/registration/gssi2026)
is mandatory**! Lunch and coffee breaks are provided for people attending on site.

## Schedule

- [09:00] Informal welcome including coffee
- [09:30] Presentations: overview of tools part I
  - Modules
  - EESSI
  - Using container images
  - Conda + mamba + pixi
  - Python + pip + venv + uv
  - R + Julia + Rust + Java
- [11:00] Coffee break
- [11:30] Presentations: overview of tools part II
  - Manually building and installing software
  - Building container images
  - EasyBuild + Spack
  - When should I use which tool?
  - Conclusions
- [12:30] Lunch
- [13:30] Hands-on
- [15:00] Coffee break
- [15:30] Hands-on (continued)
- [17:00] The end

During the hands-on sessions, we will work with a "choose your own adventure" approach.
[Exercises](#exercises) will be provided for each of the tools, which you can use to make yourself familiar with their workflow.
You can also focus on figuring out which tool(s) are most appropriate for the software you are interested in.
VSC support staff will be around to answer questions and provide hands-on help to attendees.

## Slides

The slides of the presentations can be found [here](slides-20261014.pdf).

## Recordings

The full recording of the presentations is available below.
Click a timestamp in the list of chapters to jump to that part of the video.

<div style="max-width: 1622px; margin: auto;">
  <iframe
    id="youtube-player"
    style="width: 100%; aspect-ratio: 16/9; border: 0;"
    src="https://www.youtube.com/embed/Jd3v5UC3GL4?enablejsapi=1"
    title="Getting Scientific Software Installed 2026 | VSC Training"
    referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
  </iframe>
</div>

### Chapters

<ul>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=0" onclick="jumpTo(0); return false;"><code>00:00:00</code></a> <strong>Introduction</strong><br><em>presented by Kenneth Hoste (Ghent University)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=704" onclick="jumpTo(704); return false;"><code>00:11:44</code></a> <strong>Central software stack + environment modules</strong><br><em>presented by Robin Verschoren (University of Antwerp)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=1192" onclick="jumpTo(1192); return false;"><code>00:19:52</code></a> <strong>European Environment for Scientific Software Installations (EESSI)</strong><br><em>presented by Lara Peeters (Ghent University)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=1918" onclick="jumpTo(1918); return false;"><code>00:31:58</code></a> <strong>Using Apptainer containers</strong><br><em>presented by Sam Moors (VUB)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=2813" onclick="jumpTo(2813); return false;"><code>00:46:53</code></a> <strong>Conda / Mamba / Pixi</strong><br><em>presented by Maxime Van den Bossche (KU Leuven)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=3937" onclick="jumpTo(3937); return false;"><code>01:05:37</code></a> <strong>Python: pip + venv</strong><br><em>presented by Steven Vandenbrande (KU Leuven)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=4740" onclick="jumpTo(4740); return false;"><code>01:19:00</code></a> <strong>Other language package managers: R, Julia</strong><br><em>presented by Jarne Renders (VUB)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=5853" onclick="jumpTo(5853); return false;"><code>01:37:33</code></a> <strong>Software compilation</strong><br><em>presented by Cintia Willemyns (VUB)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=6898" onclick="jumpTo(6898); return false;"><code>01:54:58</code></a> <strong>Building Apptainer containers</strong><br><em>presented by Sam Moors (VUB)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=7649" onclick="jumpTo(7649); return false;"><code>02:07:29</code></a> <strong>EasyBuild + Spack</strong><br><em>presented by Kenneth Hoste (Ghent University)</em></li>
    <li><a href="https://youtu.be/Jd3v5UC3GL4?t=8810" onclick="jumpTo(8810); return false;"><code>02:26:50</code></a> <strong>When should I use which tool + Conclusions</strong><br><em>presented by Kenneth Hoste (Ghent University)</em></li>
</ul>

<script src="https://www.youtube.com/iframe_api"></script>
<script>
  var player;
  var playerReady = false;

  function onYouTubeIframeAPIReady() {
    player = new YT.Player('youtube-player', {
      events: { onReady: function () { playerReady = true; } }
    });
  }

  function jumpTo(seconds) {
    var iframe = document.getElementById('youtube-player');
    if (playerReady) {
      player.seekTo(seconds, true);
      player.playVideo();
    } else {
      // Player API not (yet) available: reload the embed at the requested time
      iframe.src = 'https://www.youtube.com/embed/Jd3v5UC3GL4?enablejsapi=1&autoplay=1&start=' + seconds;
    }
    iframe.scrollIntoView({ behavior: 'smooth', block: 'center' });
  }
</script>

## Exercises

The following links provide instructions for the exercises related to each tool
discussed in the training:

- [Central software stack](exercises/central_software_stack)
- [EESSI](exercises/EESSI)
- [Conda / Mamba / Pixi](exercises/conda_mamba_pixi)
- [Python + pip + venv + uv](exercises/python)
- [Installing R packages](exercises/r)
- [Installing Julia packages](exercises/julia)
- [Building Apptainer containers](exercises/containers)
- [Software compilation](exercises/software_compilation)
- [EasyBuild & Spack](exercises/easybuild_spack)

You can also access the exercise material directly in the GitHub repository at
[https://github.com/vscentrum/gssi-training/tree/main/exercises/](https://github.com/vscentrum/gssi-training/tree/main/exercises/).

## Contact

This training is organised by the [Vlaams Supercomputer Centrum (VSC)](https://www.vscentrum.be/).
If you have any questions related to this training session, please contact
[support@vscentrum.be](mailto:support@vscentrum.be).

The speakers and organisers of this session are:

- Kenneth Hoste, Lara Peeters (HPC support team, Ghent University)
- Alex Domingo, Sam Moors, Jarne Renders, Cintia Willemyns (HPC support team, Vrije Universiteit Brussel)
- Steven Vandenbrande, Maxime Van den Bossche (HPC support team, KU Leuven)
- Robin Verschoren (HPC support team, University of Antwerp)

## Previous runs

Slides and video recordings from previous runs of this training sessions are
available:

- 2025: [click](https://vscentrum.github.io/gssi-training/2025)
