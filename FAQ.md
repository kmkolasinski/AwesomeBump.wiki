<h2 class="wb-stl-normal">FAQ</h2>
</div>
<div id="wb_element_instance29" class="wb_element">
<p class="wb-stl-normal"><strong>1. My graphics card supports openGL 4.0 but AwesomeBump exits  just after application start or all textures are black.</strong></p>
<p class="wb-stl-normal" style="text-align: justify;">      Make sure that you have installed the lastest graphics drivers, then run program and check the <strong>log.txt</strong> file. The first few lines of this file will tell you which openGL version is used to initialize AB (It should be greater than 3.30) and which graphics card is used by AB. Note that if your graphics card uses NVDIA Optimus technology you need to make sure that AB will be run on the NVIDIA GPU.  In order to do that you can change the settings in Nvidia Control Panel on Windows or run program with <strong>optirun</strong> command on linux systems.</p>
<p class="wb-stl-normal" style="text-align: justify;"><strong>2. I cannot run the program on linux.</strong></p>
<p class="wb-stl-normal" style="text-align: justify; padding-left: 30px;"> In order to run the program use the <strong>RunAwesomeBump.sh</strong> bash script which sets the system paths for Qt libraries, otherwise if you run the AwesomeBump executable file it may fail (unless you have installed Qt).</p>
<p class="wb-stl-normal" style="text-align: justify;"><strong>3. My Intel graphics card seems to support opengl 4.0 but AB does run.</strong></p>
<p class="wb-stl-normal" style="text-align: justify; padding-left: 30px;">Even if your <strong>Intel</strong> graphics card claims itself to support opengl 4.0 it is highly probably that it will fail when running AB. <strong>Update:</strong> Since 3.0.4 AB should run with Intel Graphics card, but I can&#8217;t promise it.</p>
<p class="wb-stl-normal" style="text-align: justify;">
</div>