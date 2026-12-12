<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Video Demo - Ibrahim</h1>
<p><strong>Video:</strong> <a href="https://drive.google.com/file/d/1ScrUrDUqJ12X5YOJbMps7PbZQ_RgEaVR/view?usp=sharing">Google Drive Link</a></p>
<p>My contribution: the data logger application and the Yocto platform that runs it on the Raspberry Pi 4.</p>
<h2>Outline</h2>
<ol>
<li>Introduction: the problem and the hardware</li>
<li>Architecture: reader thread, RAM ring buffer, writer thread, SQLite, signals</li>
<li>Build system: the two repositories, the <code>meta-data-logger</code> layer and recipe</li>
<li>Live demo: start, batched writes, stop, data check, USB reconnection</li>
<li>Challenges and lessons learned</li>
<li>Next steps</li>
</ol>
<h2>Challenges and lessons learned</h2>

Challenge | Solution | Lesson learned
-- | -- | --
Signals in a multithreaded program | Block signals before creating threads; only the main thread waits for them | Design signal handling before adding threads
A slow SD card must not stall data reception | RAM ring buffer and a separate writer thread; drop and count the oldest record when full | Define overload behavior and make it visible
An x86 binary was packaged into the ARM image | clean.sh removes local build objects | Clean local builds and check the binary architecture
libserialport is not in the Yocto core layers | Add meta-openembedded (meta-oe) and declare the dependency in the recipe | Check which layer provides each dependency
Builds changed when the app branch moved | Pin the recipe to a commit with SRCREV | Reproducible builds need fixed versions
Invalid -n values needed rejecting | Strict parsing in config.c, covered by unit tests | Validate input and test the limits


<h2>Future improvements</h2>
<ul>
<li>Remote access to the logged data from a computer over the network. The device
will be mounted on a UGV (unmanned ground vehicle), so it won't be practical
to reach it physically.</li>
</ul>
<h2>Links</h2>
<ul>
<li><a href="https://github.com/ibrahimjaime/final-project-assignment-apps-ibrahimjaime">Application repository</a></li>
<li><a href="https://github.com/ibrahimjaime/final-project-assignment-ibrahimjaime">Yocto repository</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Video Demo - Ibrahim

**Video:** PASTE_PUBLIC_LINK_HERE

My contribution: the data logger application and the Yocto platform that runs it on the Raspberry Pi 4.

## Outline

1. Introduction: the problem and the hardware
2. Architecture: reader thread, RAM ring buffer, writer thread, SQLite, signals
3. Build system: the two repositories, the `meta-data-logger` layer and recipe
4. Live demo: start, batched writes, stop, data check, USB reconnection
5. Challenges and lessons learned
6. Next steps

## Future improvements

- Remote access to the logged data from a computer over the network. The device
  will be mounted on a UGV (unmanned ground vehicle), so it won't be practical
  to reach it physically.

## Links

- [[Application repository](https://github.com/ibrahimjaime/final-project-assignment-apps-ibrahimjaime)](https://github.com/ibrahimjaime/final-project-assignment-apps-ibrahimjaime)
- [[Yocto repository](https://github.com/ibrahimjaime/final-project-assignment-ibrahimjaime)](https://github.com/ibrahimjaime/final-project-assignment-ibrahimjaime)