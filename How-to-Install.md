<h1>Clone the git repo</h1>
<p>There are no official release versions at the moment, so the code needs to be taken from the git repo.
To clone, use:</p>
<p><strong>git checkout https://github.com/DanielOpazo/MediaPlayer.git</strong></p>

<h1>Install required packages</h1>

<p>There are a few required packages that MediaPlayer uses. Install them in the same repository as the git repo.</p>

<h2>Node.js</h2>
<p>First, <a href="https://nodejs.org/en/">node.js</a> must be installed. The install instructions vary per system.</p>
<p>Node.js can be downloaded from the <a href="https://nodejs.org/en/download/">official downloads page</a></p>
<p>Node.js can also be installed on Linux using the <a href="https://nodejs.org/en/download/package-manager/">package manager</a></p>

<h2>NPM</h2>
<p><a href="https://www.npmjs.com/">NPM</a> is the package manager for JavaScript</p>
<p>If Node.js was installed using any package, NPM will also be installed. However if Node.js was installed by building from source, npm may need to be installed seperately.</p>
<h3>Express</h3>
<p>Express is a Node.js web framework. Install using the command: </p>
<p><strong>npm install express</strong></p>
<h3>fluent-ffmpeg</h3>
<p><a href="https://github.com/fluent-ffmpeg/node-fluent-ffmpeg">fluent-ffmpeg</a> is a node.js module that abstracts the complex command-line usage of ffmpeg. The module depends on <a href="http://www.ffmpeg.org/">ffmpeg</a>, which must also be installed</p>
<p>ffmpeg can be <a href="http://www.ffmpeg.org/download.html">downloaded</a>, or through the package manager on most Linux systems. For example, on Ubuntu:</p>
<p><strong>sudo apt-get install ffmpeg</strong></p>
<p>To install the package from NPM, use:</p>
<p><strong>npm install fluent-ffmpeg</strong></p>
<h2>async</h2>

<h1>Run the Server</h1>
<p>run the server with:</p>
<p><strong>nodejs appAPI.js</strong></p>
