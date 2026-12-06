---
layout: post
title:  "Enriching Rigid Body Animation with Layered Dynamic Deforamation"
date:   2026-12-06 12:00:00 -0500
categories: research
tags: [Research, Publication, Rigid Body, Deformation, Layered, Spring-Mass, FEM, Modal Analysis]
---
<style>
* {
  box-sizing: border-box;
}

.row:after {
    content: "";
    display: table;
    clear: both;
}

.column {
    float: left;
    padding: 10px;
}

.cover {
    width: 30%;
}

.info {
    width: 70%;
}

.abstract {
    font-size: small;
    padding-bottom: 20px;
}

.citation {
    font-size: medium;
    padding-bottom: 30px;
}

.links {
    padding-top: 10px;
}
</style>

<!-- Container for image, abstract, citation, and links -->
<div class="row">
    <!-- Container for cover image, links -->
    <div class="column cover">
        <a href="/pdfs/Enriching_Rigid_Body_Animation_with_Layered_Dynamic_Deformations.pdf">
        <img src="/imgs/2026-Layered-cover.png">
        </a>
        <div class="row links">
            <a href="/pdfs/Enriching_Rigid_Body_Animation_with_Layered_Dynamic_Deformations.pdf">Download PDF</a><br>
            <a href="/misc/2026-Layered.bib">BibTex</a><br>
            <a href="https://codeberg.org/FiniteFractal/uChaos">Code</a><br>
        </div>
    </div>
    <!-- Container for abstract, citation -->
    <div class="column info">
        <div class="row abstract">
            We propose enriching the visual appeal of rigid body animation by layering dynamic deformation fields onto precomputed rigid motion. The general approach of separating rigid motion from deformation is not new and authors have coupled a variety of soft body techniques to underlying rigid or skeletal motion. However, our framing of “layering” soft-body deformation onto rigid motion immediately suggests, by analogy to image compositing, employing multiple layers and filters. In this paper, we present three deformation layers—a global layer, a local layer, and a surface layer—and demonstrate that combining just two or three of these layers substantially enriches the underlying rigid animation. Our three layers are based on established techniques for animating soft bodies: modal analysis, finite element methods, spring-mass systems, and surface wave simulation. Our deformation layers are applied as a post process and do not modify the underlying rigid body animation, allowing artists to tune the soft body dynamics after settling on the rigid motion of the scene. The result is visually appealing animations at a fraction of the cost of traditional soft body animation.
        </div>
        <div class="row citation">
            A. Dahl and A. W. Bargteil<br>
            <b>"Enhancing Rigid Body Animation with Layered Dynamic Deformation."</b><br>
            ACM SIGGRAPH Conference on <i>Motion, Interaction and Games 2026</i><br>
        </div>
    </div>
</div>
<!-- Container for movie image/link -->
<div class="row" align="center">
    <a href="https://youtu.be/_EdGE2ZPLbg">
    <img src="/imgs/2026-Layered-movie.jpg">
    </a><br>
    <a href="https://youtu.be/_EdGE2ZPLbg">Full Paper Movie (1920x1080, Youtube)</a>
</div>
