---
layout: '../layouts/MarkdownPostLayout.astro'
title: "Physics Problem Related to Newton’s Law of Gravitation Leads to Fascinating Differential Equation"
pubDate: 2026-12-13
description: "Solving for the time at which two objects are separated by a certain distance when they are attracted to each other by the gravitational force. A few cool tricks allows us to use separation of variables and then solve integrals to obtain a very cool solution to a deceptively simple differential equation."
author: 'Chancellor Ceti'
tags: ["math","physics"]
---

<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc 3.11" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <meta name="author" content="Chancellor Ceti" />
  <meta name="dcterms.date" content="2026-12-13" />
  <title>Physics Problem Related to Newton’s Law of Gravitation Leads to Fascinating Differential Equation</title>
  <style>
    /* Default styles provided by pandoc.
    ** See https://pandoc.org/MANUAL.html#variables-for-html for config info.
    */
    html {
      color: #cdd6f4;
      background-color: #000500 ;
    }
    body {
      margin: 0 auto;
      hyphens: auto;
      overflow-wrap: break-word;
      background-color:#000500;
      text-rendering: optimizeLegibility;
      font-kerning: normal;
      font-size:18px;
    }
    *{
        color:#cdd6f4;
    }
    #sub_body{
        padding-left: 10vw;
      padding-right: 10vw;
      padding-top: 50px;
      padding-bottom: 50px;
    }
    @media (max-width: 600px) {
      body {
        font-size: 0.9em;
        padding: 12px;
      }
      h1 {
        font-size: 1.8em;
      }
    }
    @media print {
      html {
        background-color: white;
      }
      body {
        background-color: transparent;
        color: black;
      }
      p, h2, h3 {
        orphans: 3;
        widows: 3;
      }
      h2, h3, h4 {
        page-break-after: avoid;
      }
    }
    p {
      margin: 1em 0;
    }
    img {
      max-width: 70%;
    }
    svg {
      height: auto;
      max-width: 100%;
    }
    h1, h2, h3, h4, h5, h6 {
      margin-top: 1.4em;
    }
    h5, h6 {
      font-size: 1em;
      font-style: italic;
    }
    h6 {
      font-weight: normal;
    }
    ol, ul {
      padding-left: 1.7em;
      margin-top: 1em;
    }
    li > ol, li > ul {
      margin-top: 0;
    }
    blockquote {
      margin: 1em 0 1em 1.7em;
      padding-left: 1em;
      border-left: 2px solid #e6e6e6;
      color: #606060;
    }
    code {
      white-space: pre-wrap;
      font-family: Menlo, Monaco, Consolas, 'Lucida Console', monospace;
      font-size: 85%;
      margin: 0;
      hyphens: manual;
    }
    pre {
      margin: 1em 0;
      overflow: auto;
    }
    pre code {
      padding: 0;
      overflow: visible;
      overflow-wrap: normal;
    }
    .sourceCode {
     background-color: transparent;
     overflow: visible;
    }
    hr {
      border: none;
      border-top: 1px solid #1a1a1a;
      height: 1px;
      margin: 1em 0;
    }
    table {
      margin: 1em 0;
      border-collapse: collapse;
      width: 100%;
      overflow-x: auto;
      display: block;
      font-variant-numeric: lining-nums tabular-nums;
    }
    table caption {
      margin-bottom: 0.75em;
    }
    tbody {
      margin-top: 0.5em;
      border-top: 1px solid #1a1a1a;
      border-bottom: 1px solid #1a1a1a;
    }
    th {
      border-top: 1px solid #1a1a1a;
      padding: 0.25em 0.5em 0.25em 0.5em;
    }
    td {
      padding: 0.125em 0.5em 0.25em 0.5em;
    }
    header {
      margin-bottom: 4em;
      text-align: center;
    }
    #TOC li {
      list-style: none;
    }
    #TOC ul {
      padding-left: 1.3em;
    }
    #TOC > ul {
      padding-left: 0;
    }
    #TOC a:not(:hover) {
      text-decoration: none;
    }
    span.smallcaps{font-variant: small-caps;}
    div.columns{display: flex; gap: 1.5em;}
    div.column{flex: auto;}
    @media screen {
    div.columns{gap: min(4vw, 1.5em);}
    div.column{overflow-x: auto;}
    }
    div.hanging-indent{margin-left: 1.5em; text-indent: -1.5em;}
    /* The extra [class] is a hack that increases specificity enough to
       override a similar rule in reveal.js */
    ul.task-list[class]{list-style: none;}
    ul.task-list li input[type="checkbox"] {
      font-size: inherit;
      width: 0.8em;
      margin: 0 0.8em 0.2em -1.6em;
      vertical-align: middle;
    }
  </style>
  <script defer=""
  src="https://cdn.jsdelivr.net/npm/katex@0.15.1/dist/katex.min.js"></script>
  <script>document.addEventListener("DOMContentLoaded", function () {
 var mathElements = document.getElementsByClassName("math");
 var macros = [];
 for (var i = 0; i < mathElements.length; i++) {
  var texText = mathElements[i].firstChild;
  if (mathElements[i].tagName == "SPAN") {
   katex.render(texText.data, mathElements[i], {
    displayMode: mathElements[i].classList.contains('display'),
    throwOnError: false,
    macros: macros,
    fleqn: false
   });
}}});
  </script>
  <link rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/katex@0.15.1/dist/katex.min.css" />
</head>
<body>
<div id="sub_body">
    <header id="title-block-header">
<h1 class="title">Physics Problem Related to Newton’s Law of Gravitation
Leads to Fascinating Differential Equation</h1>
<p class="author">Chancellor Ceti</p>
<p class="date">2026-12-13</p>
</header>
<nav id="TOC" role="doc-toc">
<ul>
<li><a href="#introduction" id="toc-introduction">Introduction</a></li>
<li><a href="#setting-up-the-differential-equation"
id="toc-setting-up-the-differential-equation">Setting up the
differential equation</a></li>
<li><a href="#separation-of-variables"
id="toc-separation-of-variables">Separation of variables</a></li>
<li><a href="#solving-in-the-case-where-b0"
id="toc-solving-in-the-case-where-b0">Solving in the case where <span
class="math inline">B&gt;0</span></a></li>
<li><a href="#solving-in-the-case-where-b0-1"
id="toc-solving-in-the-case-where-b0-1">Solving in the case where <span
class="math inline">B&lt;0</span></a></li>
<li><a href="#checking-the-solution-works"
id="toc-checking-the-solution-works">Checking the solution
works</a></li>
<li><a href="#conclusion" id="toc-conclusion">Conclusion</a></li>
</ul>
</nav>
<h1 id="introduction">Introduction</h1>
<p>Today I present to you one of my favorite physics problems. Whether
it’s even "physics" is debatable because it is so math-heavy (perhaps
that is part of why I like it), but it is fascinating nonetheless, which
is why I am discussing it here on my blog.</p>
<p>The problem is as follows. Suppose a body of mass <span
class="math inline">m</span> and another body of mass <span
class="math inline">M</span> are moving towards each other under the
force of gravity. At time <span class="math inline">t=0</span>, they
begin at a distance <span class="math inline">r_0</span> from each
other, with that distance changing at an initial rate <span
class="math inline">y_0</span>. How long does it take for the two bodies
to reach a distance <span class="math inline">r_1</span> from each
other?</p>
<p>I must give credit to the YouTube channel dr3213 for first
introducing me to a version of this problem in <a
href="https://www.youtube.com/watch?v=Oxcw8SdmAhI">this video of
his</a>. My version of the problem differs from his in a few respects
however. Firstly, I do not assume the initial velocity <span
class="math inline">y_0</span> equals zero; second, I don’t assume one
body has a mass so much greater than the other (<span
class="math inline">M\gg m</span>) that its movement is negligible. The
solution to his version of the problem is very similar to the solution
of the problem I have posed, but I prefer my version because it’s cool
to have a more general result that is also more accurate.</p>
<p>With that preamble out of the way, let us begin.</p>
<h1 id="setting-up-the-differential-equation">Setting up the
differential equation</h1>
<p>If the position of the body of mass <span
class="math inline">m</span> is represented by the vector <span
class="math inline">\mathbf{r}_m</span> and the body of mass <span
class="math inline">M</span> has its position represented by <span
class="math inline">\mathbf{r}_M</span>, then Newton’s law of
gravitation yields</p>
<p><span
class="math display">m\ddot{\mathbf{r}}_m=\frac{GMm}{|\mathbf{r}_M-\mathbf{r}_m|^3}(\mathbf{r}_M-\mathbf{r}_m)</span></p>
<p><span
class="math display">M\ddot{\mathbf{r}}_M=\frac{-GMm}{|\mathbf{r}_m-\mathbf{r}_M|^3}(\mathbf{r}_M-\mathbf{r}_m)</span></p>
<p>Note that the signs in both equations are chosen so that the
acceleration vector for each body is directed towards the position
vector of the other body (gravitational attraction).</p>
<p>Simple division yields</p>
<p><span
class="math display">\ddot{\mathbf{r}}_m=\frac{GM}{|\mathbf{r}_M-\mathbf{r}_m|^3}(\mathbf{r}_M-\mathbf{r}_m)</span></p>
<p><span
class="math display">\ddot{\mathbf{r}}_M=\frac{-Gm}{|\mathbf{r}_m-\mathbf{r}_M|^3}(\mathbf{r}_M-\mathbf{r}_m)</span></p>
<p>Now notice something interesting. Since we are interested in the
distance between the two bodies, we are essentially trying to find the
magnitude of the vector <span
class="math inline">\mathbf{r}=\mathbf{r}_M-\mathbf{r}_m</span>.
Conveniently for us, we can obtain the second derivative of this
relative displacement vector (see the beginnings of a differential
equation?) by subtraction of the above expressions:</p>
<p><span
class="math display">\ddot{\mathbf{r}}=\ddot{\mathbf{r}}_M-\ddot{\mathbf{r}}_m=\frac{-Gm}{|\mathbf{r}_M-\mathbf{r}_m|^3}(\mathbf{r}_M-\mathbf{r}_m)-\frac{GM}{|\mathbf{r}_M-\mathbf{r}_m|^3}(\mathbf{r}_M-\mathbf{r}_m)</span></p>
<p><span
class="math display">\ddot{\mathbf{r}}=\frac{-G(M+m)}{|\mathbf{r}|^3}\mathbf{r}</span></p>
<p>Now if we drop the boldface from <span
class="math inline">\mathbf{r}</span> we can define (in the usual
manner) <span class="math inline">r=|\mathbf{r}|</span>, and similarly
<span class="math inline">\ddot{r}=|\ddot{\mathbf{r}}|</span>. Then we
find</p>
<p><span class="math display">\ddot{r}=\frac{-G(M+m)}{r^2}</span></p>
<p>This has given us a differential equation for <span
class="math inline">r</span>, the distance between the two bodies!</p>
<h1 id="separation-of-variables">Separation of variables</h1>
<p>At first glance, it isn’t clear how to proceed with this equation.
However, if you stare into the depths of the differential equations
soul, it will stare into the depths of your soul as well and eventually
telepathically convey the next step to you. This is how I realized that
the expression on the right-hand side can turn into the derivative of
<span class="math inline">\frac{G(M+m)}{r}</span> if multiplied by a
factor of <span class="math inline">\dot{r}</span>. If we multiply by
<span class="math inline">\dot{r}</span> on the left-hand side as well,
we obtain</p>
<p><span
class="math display">\ddot{r}\dot{r}=\frac{-G(M+m)\dot{r}}{r^2}</span></p>
<p>The discerning reader will note that this is in the perfect form for
applying separation of variables. If we integrate with respect to <span
class="math inline">t&#39;</span> on the left-hand side and with respect
to <span class="math inline">r&#39;</span> on the right-hand side, we
get</p>
<p><span
class="math display">\int_{0}^{t}\ddot{r}\dot{r}\,dt&#39;=G(M+m)\int_{r_0}^{r(t)}\frac{\,d}{\,dr&#39;}\left(\frac{1}{r&#39;}\right)\,dr&#39;</span></p>
<p>The right-hand side integrates out to <span
class="math inline">G(M+m)\left(\frac{1}{r(t)}-\frac{1}{r_0}\right)</span>.
On the left-hand side, we can use u-substitution with <span
class="math inline">u=\dot{r}</span> and <span
class="math inline">\,dt&#39;=\frac{1}{\ddot{r}}\,du</span> (thus
the second derivative cancels out as a result of the change of
variables)</p>
<p><span
class="math display">\int_{0}^{t}\ddot{r}\dot{r}\,dt&#39;=\int_{\dot{r}(0)}^{\dot{r}(t)}u\,du=\frac{\left[\dot{r}(t)\right]^2-\left[\dot{r}(0)\right]^2}{2}</span></p>
<p>Note that <span class="math inline">\dot{r}(0)=y_0</span> since <span
class="math inline">\dot{r}</span> represents the rate of change in
distance between the two bodies, and the problem defined this quantity
as equal to <span class="math inline">y_0</span> at the start.
Substituting this in and setting the expression equal to the right-hand
side of the previous form, we get</p>
<p><span
class="math display">\frac{\left[\dot{r}(t)\right]^2-y_0^2}{2}=G(M+m)\left(\frac{1}{r(t)}-\frac{1}{r_0}\right)</span></p>
<p>Now we rearrange terms on both sides to isolate <span
class="math inline">\dot{r}(t)</span></p>
<p><span
class="math display">\dot{r}(t)=\pm\sqrt{2G\left(M+m\right)\left(\frac{1}{r(t)}-\frac{1}{r_0}\right)+y_0^2}</span></p>
<p>We want the negative square root because as the objects get closer,
the distance <span class="math inline">r</span> must be decreasing,
implying <span class="math inline">\dot{r}&lt;0</span>. Taking this into
account, and grouping terms more conveniently, we find</p>
<p><span
class="math display">\dot{r}(t)=-\sqrt{\frac{2G(M+m)}{r(t)}+\left(y_0^2-\frac{2G(M+m)}{r_0}\right)}</span></p>
<p>If we define constants <span class="math inline">a=2G(M+m)</span> and
<span class="math inline">B=y_0^2-\frac{2G(M+m)}{r_0}</span>, and we use
the convention that <span class="math inline">r=r(t)</span>, this can be
rewritten as</p>
<p><span
class="math display">\frac{\,dr}{\,dt}=-\sqrt{\frac{a}{r}+B}</span></p>
<p>Separation of variables can now be easily applied to this
expression</p>
<p><span
class="math display">\frac{\,dr}{-\sqrt{\frac{a}{r}}+B}=\,dt</span></p>
<p>Integration yields</p>
<p><span
class="math display">\int_{r_0}^{r}\frac{\,dr}{-\sqrt{\frac{a}{r}}+B}=\int_{0}^{t}\,dt</span></p>
<p><span
class="math display">-\int_{r_0}^{r}\frac{\,dr}{\sqrt{\frac{a}{r}}+B}=t</span></p>
<p>The solution to this problem has essentially now been reduced to just
solving this integral. Once we’ve done that, we will have an expression
in terms of <span class="math inline">r</span> for the time at which the
two bodies are separated by that distance.</p>
<h1 id="solving-in-the-case-where-b0">Solving in the case where <span
class="math inline">B&gt;0</span></h1>
<p>We begin with solving this integral in the case where <span
class="math inline">B&gt;0</span> (note that <span
class="math inline">a</span> is always positive but the sign of <span
class="math inline">B</span> depends on what <span
class="math inline">y_0</span> and <span class="math inline">r_0</span>
are defined to be). The first few steps will work equally well for <span
class="math inline">B&lt;0</span>, but after that, the solutions require
different approaches.</p>
<p><span
class="math display">t=-\int_{r_0}^{r}\frac{\,dr}{\sqrt{\frac{a}{r}}+B}=-\int_{r_0}^{r}\frac{\,dr}{\sqrt{\frac{a+Br}{r}}}=-\int_{r_0}^{r}\frac{\sqrt{r}\,dr}{\sqrt{a+Br}}</span></p>
<p>Make the u-substitution <span class="math inline">u=\sqrt{r}</span>
to get</p>
<p><span class="math display">t=-2
\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{u^2\,du}{\sqrt{a+Bu^2}}=-2
\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\frac{1}{B}\left(a+Bu^2-a\right)}{\sqrt{a+Bu^2}}\,du</span></p>
<p><span class="math display">\begin{equation}
t=-\frac{2}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du+\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a+Bu^2}}
\end{equation}</span></p>
<p>To solve the first integral <span
class="math inline">\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du</span>,
make the u-substitution <span
class="math inline">u=\sqrt{\frac{a}{B}}\tan \theta</span> and use the
trigonometric identity <span
class="math inline">1+\tan^2(\theta)=\sec^2(\theta)</span>. Please note
that I am omitting the bounds of integration in <span
class="math inline">\theta</span> because I am lazy and will go back to
the <span class="math inline">u</span> bounds soon.</p>
<p><span
class="math display">\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du=\int
\left(\sqrt{a}\sec \theta\right)\left(\sqrt{\frac{a}{B}}\sec^2
(\theta)\right)\,d \theta=\frac{a}{\sqrt{B}}\int
\sec^3(\theta)\,d\theta</span></p>
<p>This can be done using integration by parts, with <span
class="math inline">u=\sec \theta</span> and <span
class="math inline">\,dv=\sec^2(\theta)</span>. Most readers of the blog
will doubtless have seen this before, but I am presenting it again
because it’s fun (and also because my average reader demographic skews
toward mid-fifties "I can’t remember any of this, it is too far back in
the past").</p>
<p><span class="math display">\begin{align*}
    \int \sec^3(\theta)\,d\theta =\sec \theta \tan \theta-\int \sec
\theta \tan^2(\theta)\,d\theta\\
    =\sec\theta\tan\theta-\int \sec \theta
\left(\sec^2(\theta)-1\right)\,d\theta
\end{align*}</span></p>
<p>If we move the right-hand side integral of <span
class="math inline">\int \sec^3(\theta)</span> onto the left-hand side
to combine them, we get</p>
<p><span class="math display">2\int
\sec^3(\theta)\,d\theta=\sec\theta\tan\theta+\int \sec
\theta\,d\theta</span></p>
<p><span class="math display">\int
\sec^3(\theta)\,d\theta=\frac{1}{2}\sec\theta\tan\theta+\frac{1}{2}\ln|\sec\theta+\tan\theta|</span></p>
<p>Recalling our original integral, we find</p>
<p><span
class="math display">\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du=\frac{a}{2\sqrt{B}}\sec\theta\tan\theta+\frac{a}{2\sqrt{B}}\ln|\sec\theta+\tan\theta|</span></p>
<p>Now we need to go back to an expression in terms of <span
class="math inline">r</span> instead of <span
class="math inline">\theta</span>. Recall that <span
class="math inline">u=\sqrt{\frac{a}{B}}\tan\theta</span> and <span
class="math inline">u=\sqrt{r}</span> i.e. <span
class="math inline">\tan\theta=\sqrt{\frac{rB}{a}}</span>.</p>
<p>If we draw a triangle representing this, we can find what <span
class="math inline">\sec\theta</span> equals in terms of <span
class="math inline">r</span>.</p>
<figure id="fig:triangle" data-latex-placement="H">
<img src="/images/theta-triangle-1.png" style="width:80.0%" />
<figcaption>Right triangle with angle <span
class="math inline">\theta</span> to aid in calculation of <span
class="math inline">\sec\theta</span></figcaption>
</figure>
<p>From the above triangle, it is clear that <span
class="math inline">\sec\theta=\sqrt{\frac{rB+a}{a}}</span>.
Therefore,</p>
<p><span
class="math display">\frac{a}{2\sqrt{B}}\sec\theta\tan\theta=\frac{a}{2\sqrt{B}}\sqrt{\frac{rB+a}{a}}\sqrt{\frac{rB}{a}}=\frac{1}{2}\sqrt{r^2B+ar}</span></p>
<p><span
class="math display">\sec\theta+\tan\theta=\sqrt{\frac{rB}{a}}+\sqrt{\frac{rB+a}{a}}</span></p>
<p><span
class="math display">\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du=\left.\frac{1}{2}\sqrt{r^2B+ar}+
    \frac{a}{2\sqrt{B}}\ln\left(\left|\sqrt{\frac{rB}{a}}+\sqrt{\frac{rB+a}{a}}\right|
\right)\right|_{r_0}^{r}</span></p>
<p>If we then evaluate at <span class="math inline">r</span> and <span
class="math inline">r_0</span> (please excuse my usage of <span
class="math inline">r</span> both in the evaluation bar limits and
within the expression, it hopefully doesn’t cause confusion), we
find</p>
<p><span class="math display">\begin{align*}
    \int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du
    &amp;= \frac{1}{2}\left(\sqrt{r^2B+ar}-\sqrt{r_0^2B+ar_0}\right) \\
    &amp;\quad
+\frac{a}{2\sqrt{B}}\ln\left(\frac{\sqrt{rB}+\sqrt{rB+a}}{\sqrt{r_0B}+\sqrt{r_0B+a}}\right)
\end{align*}</span></p>
<p>Note that the logarithm simplified in this manner because</p>
<p><span class="math display">\begin{align*}
    \ln\left(\left|\sqrt{\frac{rB}{a}}+\sqrt{\frac{rB+a}{a}}\right|
\right)-\ln\left(\left|\sqrt{\frac{r_0B}{a}}+\sqrt{\frac{r_0B+a}{a}}\right|
\right)&amp;= \\
    \ln\left(\frac{\frac{1}{\sqrt{a}}\left|\sqrt{rB}+\sqrt{rB+a}\right|}{\frac{1}{\sqrt{a}}\left|\sqrt{r_0B}+\sqrt{r_0B+a}\right|}
\right)=    \ln\left(\frac{\sqrt{rB}+\sqrt{rB+a}}{\sqrt{r_0B}+\sqrt{r_0B+a}}
\right)
\end{align*}</span></p>
<p>Note we can drop the absolute value sign because all the quantities
involved here are positive.</p>
<p>Now, journeying back through space and time, let us solve the other
main integral
<span
class="math display">\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a+Bu^2}}</span></p>
<p>Begin by making the u-substitution <span
class="math inline">u=\sqrt{\frac{a}{B}}x</span> and then another
substitution <span class="math inline">x=\tan\theta</span> (taking
advantage of the fact that <span
class="math inline">\sqrt{1+\tan^2(\theta)}=\sec\theta</span>)</p>
<p><span class="math display">\begin{align*}
    \frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a+Bu^2}}&amp;=\frac{2a^{3/2}}{B^{3/2}}\int_{\sqrt{\frac{r_0B}{a}}}^{\sqrt{\frac{rB}{a}}}
\frac{\,dx}{\sqrt{a+ax^2}} \\
                                                                      &amp;=\frac{2a^{3/2}}{B^{3/2}}\int
\frac{\sec^2(\theta)\,d\theta}{\sqrt{a}\sec\theta}\\
                                                                      &amp;=\frac{2a}{B^{3/2}}\int
\sec\theta\,d\theta\\
                                                                      &amp;=\frac{2a}{B^{3/2}}\ln|\sec\theta+\tan\theta|
\end{align*}</span></p>
<p>To go back from <span class="math inline">\theta</span> to <span
class="math inline">r</span> bounds, do basic arithmetic to find that
<span class="math inline">\tan\theta=\sqrt{\frac{rB}{a}}</span>. This is
the same relation we found for our earlier u-substitution, so we can use
the same value found for <span class="math inline">\sec\theta</span> !
Copying all the simplification we did before (same bounds of evaluation
and same logarithm), we find that</p>
<p><span
class="math display">\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a+Bu^2}}=\frac{2a}{B^{3/2}}\ln\left(\frac{\sqrt{rB}+\sqrt{rB+a}}{\sqrt{r_0B}+\sqrt{r_0B+a}}\right)</span></p>
<p>If we now recall our initial formula <span
class="math inline">t=-\frac{2}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du+\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a+Bu^2}}</span>,
we can combine all of this and find</p>
<p><span class="math display">\begin{align*}
t&amp;=
\frac{-1}{B}\left(\sqrt{r^2B+ar}-\sqrt{r_0^2B+ar_0}\right)+\frac{a}{B^{3/2}}\ln\left(\frac{\sqrt{rB}+\sqrt{rB+a}}{\sqrt{r_0B}+\sqrt{r_0B+a}}\right)
\end{align*}</span></p>
<p>The combining of terms is a bit messy and requires looking back and
forth between several different pages, but once the initial shock has
receded, it’s a simple calculation that the reader can easily verify for
themselves.</p>
<p>This, then, is the answer to our problem in the case where <span
class="math inline">B&gt;0</span> (recall that <span
class="math inline">B=y_0^2-\frac{2G(M+m)}{r_0}</span>). A gnarly
solution to a deceptively simple differential equation – awesome! Now
let us solve for the case where <span
class="math inline">B&lt;0</span>.</p>
<h1 id="solving-in-the-case-where-b0-1">Solving in the case where <span
class="math inline">B&lt;0</span></h1>
<p>The first few steps we followed in the above section remain the same
even though <span class="math inline">B&lt;0</span>, so we can start
with this form.</p>
<p><span class="math display">\begin{equation}
t=-\frac{2}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a+Bu^2}\,du+\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a+Bu^2}}
\end{equation}</span></p>
<p>However, at this point, we have to follow a slightly different
process unless we want to get an expression with square roots of
negative numbers. While that’s also possible, I find it easier to
proceed this way.</p>
<p>Begin by writing <span class="math inline">D=-B</span> so that <span
class="math inline">D</span> is a positive constant. Then we can
write</p>
<p><span
class="math display">t=-\frac{2}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a-Du^2}\,du+\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a-Du^2}}</span></p>
<p>Let’s begin by solving the first integral. Make the u-substitution
<span class="math inline">u=\sqrt{\frac{a}{D}}x</span> and find</p>
<p><span class="math display">\begin{align*}
    -\frac{2}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a-Du^2}\,du&amp;=-\frac{2}{B}\sqrt{\frac{a}{D}}\int_{\sqrt{\frac{r_0D}{a}}}^{\sqrt{\frac{rD}{a}}}\sqrt{a}\sqrt{1-x^2}\,dx\\
                                                             &amp;=\frac{-2a}{B\sqrt{-B}}\int_{\sqrt{\frac{r_0D}{a}}}^{\sqrt{\frac{rD}{a}}}\sqrt{1-x^2}\,dx
\end{align*}</span></p>
<p>We then make the substitution <span
class="math inline">x=\sin\theta</span>, yielding</p>
<p><span class="math display">\begin{align*}
  \frac{-2a}{B\sqrt{-B}}\int_{\sqrt{\frac{r_0D}{a}}}^{\sqrt{\frac{rD}{a}}}\sqrt{1-x^2}\,dx=  \frac{-2a}{B\sqrt{-B}}\int
\cos^2(\theta)\,d\theta
\end{align*}</span></p>
<p>The integral <span class="math inline">\int
\cos^2(\theta)\,d\theta</span> can be solved using <span
class="math inline">\cos^2(\theta)=\frac{1+\cos(2\theta)}{2}</span>,
yielding</p>
<p><span class="math display">\begin{align*}
    \frac{-2a}{B\sqrt{-B}}\int
\cos^2(\theta)\,d\theta&amp;=\frac{-2a}{B\sqrt{-B}}\left(\frac{\theta}{2}+\frac{\sin(2\theta)}{4}\right)=\\
    \frac{-2a}{B\sqrt{-B}}\left(\frac{\theta}{2}+\frac{\cos(\theta)\sin(\theta)}{2}\right)
\end{align*}</span></p>
<p>To get this expression in terms of <span class="math inline">r</span>
and <span class="math inline">r_0</span>, note that algebraic
manipulation of our u-substitution definitions yields <span
class="math inline">\sin\theta=\sqrt{\frac{rD}{a}}=\sqrt{\frac{-rB}{a}}</span>.
Therefore <span
class="math inline">\theta=\arcsin\left(\sqrt{\frac{-rB}{a}}\right)</span>
and <span
class="math inline">\cos\theta=\sqrt{1-\sin^2(\theta)}=\sqrt{1+\frac{rB}{a}}</span>.</p>
<p>Thus,</p>
<p><span class="math display">\begin{align*}
    -\frac{2}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\sqrt{a-Du^2}\,du&amp;=\\
    \left.\frac{-a}{B\sqrt{-B}}\left(\arcsin\left(\sqrt{\frac{-rB}{a}}\right)+\sqrt{\frac{-Br}{a}}\sqrt{1+\frac{rB}{a}}\right)\right|_{r_0}^{r}
\end{align*}</span></p>
<p>Note that the <span class="math inline">\frac{1}{2}</span> factors
inside the parentheses have been absorbed into the constant factor
outside them.</p>
<p>To solve the other integral <span
class="math inline">\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a-Du^2}}</span>,
begin with the same u-substitution <span
class="math inline">u=\sqrt{\frac{a}{D}}x</span></p>
<p><span class="math display">\begin{align*}
    \frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a-Du^2}}&amp;=\\
    \frac{2a}{B}\sqrt{\frac{a}{-B}}\int_{\sqrt{\frac{-r_0B}{a}}}^{\sqrt{\frac{-rB}{a}}}\frac{\,dx}{\sqrt{a}\sqrt{1-x^2}}&amp;=\\
    \frac{2a}{B\sqrt{-B}}\int_{\sqrt{\frac{-r_0B}{a}}}^{\sqrt{\frac{-rB}{a}}}\frac{\,dx}{\sqrt{1-x^2}}
\end{align*}</span></p>
<p>Now make the substitution <span
class="math inline">x=\sin\theta</span> to find</p>
<p><span
class="math display">\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a-Du^2}}=\frac{2a}{B\sqrt{-B}}\int
\frac{\cos\theta\,d\theta}{\cos\theta}=\frac{2a\theta}{B\sqrt{-B}}</span></p>
<p>As before, <span
class="math inline">\theta=\arcsin\left(\sqrt{\frac{-rB}{a}}\right)</span>,
so</p>
<p><span
class="math display">\frac{2a}{B}\int_{\sqrt{r_0}}^{\sqrt{r}}\frac{\,du}{\sqrt{a-Du^2}}=\left.\frac{2a}{B\sqrt{-B}}\arcsin\left(\sqrt{\frac{-rB}{a}}\right)\right|_{r_0}^{r}</span></p>
<p>Now we can combine the terms from our two integrals (note that we
also simplify the constants in the square roots) to obtain</p>
<p><span class="math display">\begin{align*}
t &amp;=
\frac{a}{B\sqrt{-B}}\left[\arcsin\left(\sqrt{\frac{-rB}{a}}\right)-\arcsin\left(\sqrt{\frac{-r_0B}{a}}\right)\right]
\\
  &amp;\quad -\frac{1}{B}\left(\sqrt{ar+r^2B}-\sqrt{ar_0+r_0^2B}\right)
\end{align*}</span></p>
<p>Very cool! We have now solved the differential equation in both cases
(<span class="math inline">B&gt;0</span> and <span
class="math inline">B&lt;0</span>). Returning to the original
formulation of the problem, if we want to find the time <span
class="math inline">t</span> when the two bodies are separated by a
distance <span class="math inline">r_1</span>, we just plug <span
class="math inline">r_1</span> in as the value for <span
class="math inline">r</span> and evaluate this large expression (also
plugging in values for <span class="math inline">a</span>, <span
class="math inline">B</span>, and <span class="math inline">r_0</span>)
which we have found is equal to the time <span
class="math inline">t</span>.</p>
<h1 id="checking-the-solution-works">Checking the solution works</h1>
<p>If we wanted to verify that the solution works (at least in the <span
class="math inline">B&lt;0</span> case), we could calculate what the
<span class="math inline">B&lt;0</span> case’s answer gives in the case
of a small object being attracted to Earth, and then compare that to
what <span class="math inline">F=mg</span> predicts.</p>
<figure id="fig:earth-gravity" data-latex-placement="H">
<img src="/images/earth-gravity.png" style="width:80.0%" />
<figcaption>Plot of time it would take for an object with 1 kilogram of
mass to reach Earth's surface as a function of starting distance from the
surface. The white curve is the exact solution calculated in this post,
while the pink curve is <span
class="math inline">t=\sqrt{\frac{2h}{g}}</span></figcaption>
</figure>
<p>As the above figure shows, our solution in the <span
class="math inline">B&lt;0</span> case matches almost perfectly with
that predicted by <span class="math inline">F=mg</span>, with an error
of <span class="math inline">5\%</span> only appearing when an object
(<span class="math inline">m=1 \text{ kg}</span>) starts at a distance
of roughly <span class="math inline">388675</span> meters away from the
Earth’s surface, which is where the <span
class="math inline">F=mg</span> approximation to gravitational force
begins to noticeably break down (the underlying assumption is that the
distance between the Earth’s surface and an object is so negligible that
the distance between their centers of mass can be approximated as just
the radius of the Earth). Checking the <span
class="math inline">B&gt;0</span> case is a bit trickier and involves
differentiating our answer and making sure that it equals <span
class="math inline">\frac{-1}{\sqrt{\frac{a}{r}}+B}</span>, in agreement
with our original differential equation. I am not going to show all the
steps to do that here (I trust anyone who’s gotten this far can
calculate a derivative), but I had Gemini do the calculation and
it checked out.</p>
<h1 id="conclusion">Conclusion</h1>
<p>Restating our solution succinctly (to the extent possible), if we have two bodies of mass <span class="math inline">M</span> and <span
class="math inline">m</span>, assuming they start at a
distance <span class="math inline">r_0</span> from each other with the distance changing at a rate <span class="math inline">y_0</span>, the time at which they will be at a distance <span
class="math inline">r</span> from each other will depend on the sign
of <span class="math inline">y_0^2-\frac{2G(M+m)}{r_0}</span>. If we
define <span class="math inline">a=2G(M+m)</span> and <span
class="math inline">B=y_0^2-\frac{2G(M+m)}{r_0}</span>, then if <span
class="math inline">B&gt;0</span></p>
<p><span class="math display">\begin{align*}
t&amp;=
\frac{-1}{B}\left(\sqrt{r^2B+ar}-\sqrt{r_0^2B+ar_0}\right)+\frac{a}{B^{3/2}}\ln\left(\frac{\sqrt{rB}+\sqrt{rB+a}}{\sqrt{r_0B}+\sqrt{r_0B+a}}\right)
\end{align*}</span></p>
<p>and if <span class="math inline">B&lt;0</span>,</p>
<p><span class="math display">\begin{align*}
t &amp;=
\frac{a}{B\sqrt{-B}}\left[\arcsin\left(\sqrt{\frac{-rB}{a}}\right)-\arcsin\left(\sqrt{\frac{-r_0B}{a}}\right)\right]
\\
  &amp;\quad -\frac{1}{B}\left(\sqrt{ar+r^2B}-\sqrt{ar_0+r_0^2B}\right)
\end{align*}</span></p>
<p>Part of why I like this problem so much is that it’s rather unusual
to find a differential equation that lends itself so naturally to
solving for time as a function of position. Some differential equations
(particularly those solved by separation of variables) can be
conveniently solved for either of two variables as a function of the
other, but this differential equation is somewhat unique in how you can
only solve for <span class="math inline">t</span> as a function of <span
class="math inline">r</span> and going the other way around is
impossible without using numerical methods. Apart from that, it is just
immensely satisfying to find such an accurate (and cool-looking)
solution to a rather complicated problem.</p>
<p>I hope you have enjoyed this blog post. As always, please contact me
if you have any questions or comments (contact information is in the
about page of this website).</p>
</div>
</body>
</html>
