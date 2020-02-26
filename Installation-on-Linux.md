Installation For Octave 5.1 on Linux Ubuntu 18.04 Bionic/Linux Mint 19
## The Measurement Chain
The measurement chain will have the following structure:
Arta -> arta_loop [->] octave_loop -> mainPlay.m -> your soundcard playback -> DUT/calibration adapter -> your soundcard capture -> mainRec.m -> octave_loop [->] arta_loop -> Arta

## Compiling Octave 5.1
* Octave 5.1 still has no PPA deb package, must be compiled
* However the compilation process is [simple on Ubuntu Bionic](https://www.math.univ-paris13.fr/~cuvelier/Octave/Ubuntu_18-04LTS.html)
* Add the newly compiled and installed octave to path

``` bash
echo 'PATH=$PATH:/usr/local/OCTAVE/5.1.0/bin/' >> ~/.profile
```
* Run bash again for the added path to take effect, check with

``` bash
echo $PATH
```
## Installing Required Octave Packages
* [Compile and test playrec.mex](https://github.com/pavhofman/nonlinear-compensation/wiki/Playrec-Compilation-on-Linux)
* Install required octave packages for the compensation. First install required header libraries and tools for compilation:
``` bash
sudo apt-get install  libzmq5-dev libpq-dev units
```
* Start octave (either commandline version or gui with octave --gui) and call in octave in the following order:
``` octave
pkg install -forge -verbose general
pkg install -forge -verbose struct
pkg install -forge -verbose control
pkg install -forge -verbose miscellaneous
pkg install -forge -verbose zeromq
pkg install -forge -verbose io
pkg install -forge -verbose statistics
pkg install -forge -verbose optim
pkg install -forge -verbose instrument-control
```

* Unfortunately the database package is not ready for Octave 5.1 yet https://sourceforge.net/p/octave/package-releases/372/ . It must be compiled from a downloaded archive:

``` bash
wget https://sourceforge.net/p/octave/package-releases/372/attachment/database-2.4.4.tar.gz
```
In octave:
``` octave
pkg install -verbose database-2.4.4.tar.gz
```

## Configuring Alsa Loop
* Load snd-aloop module
``` bash
sudo modprobe snd-aloop
```
* Load the module permanently
``` bash
sudo bash -c "echo snd-aloop >> /etc/modules-load.d/modules.conf"
```
## Naming Loop Devices
* Create local alsa config ~/.asoundrc
``` bash
cat > ~/.asoundrc <<'_EOF'
pcm.octave_loop {
  type hw
  card "Loopback"
  device 0
  format S32_LE
  channels 2
}

pcm.arta_loop {
  type hw
  card "Loopback"
  device 1
  format S32_LE
  channels 2
}
_EOF
```
## Disabling the Needed Sound Devices in Pulseaudio
Pulseaudio (PA) is very greedy and acquires (keeps open) any soundcard (including loopback cards) it finds. It does it randomly, causing weird complications. Fortunately PA can be told to ignore any soundcard.
* Open the PA config screen (right-click on the speaker icon -> Settings or run pavucontrol (sudo aptitude install pavucontrol) 
* -> Hardware tab -> for your soundcard and the loopback cards set "Off" (or "Disable", always the last item of the selection).
## Installing & Configuring Wine
* Arta requires windows emulation layer Wine
* Default wine configuration uses pulseaudio -> change to alsa
* Default alsa driver offers only soundcards, no PCM devices -> configure register entries (for details see [Wine Alsa Configuration](https://wiki.winehq.org/Sound#ALSA))
``` bash
sudo apt-get install winehq-stable winetricks
winetricks sound=alsa
wine reg ADD 'HKCU\Software\Wine\Drivers\winealsa.drv' /v ALSAOutputDevices /t REG_MULTI_SZ /d arta_loop
wine reg ADD 'HKCU\Software\Wine\Drivers\winealsa.drv' /v ALSAInputDevices /t REG_MULTI_SZ /d arta_loop
```

## Installing, Configuring, and Checking Arta
Download Arta from [Arta download page](http://www.artalabs.hr/download.htm) and run the installer in wine
``` bash
cd ~
wget http://www.artalabs.hr/download/ArtaSetup192.exe
wine ArtaSetup192.exe
```
* Run Arta from main menu
* Check Arta with your soundcard: select your device for playback/capture, connect analog loop, start Arta generator and check arta spectrum
* Setup your soundcard playback/capture levels and playback/capture ports (key 'M' (un)mutes, 'space' selects inputs):
``` bash
alsamixer -c YOUR_CARD_ALSA_ID
```
* When the soundcard is correctly configured, switch Arta devices to In: arta_loop, Out: arta_loop

## Installing & Configuring the Compensation Tool
* Clone github repo, copy compiled playrec.mex to the octave directory:
``` bash
cd ~/work
git clone https://github.com/pavhofman/nonlinear-compensation.git
cp ~/work/playrec/playrec.mex ~/work/nonlinear-compensation/octave/

```
## Configuring the Tool
* Find Out Playrec IDs of Sound Devices:
``` bash
cd ~/work/nonlinear-compensation/octave
octave mainListPlayrecDevs.m
```
* From the list remember IDs of octave_loop and your HW soundcard devices and enter them into the config files copied from examples. The example config options are explained in their comments. Basically just configure playrec IDs for recording and playback devices for each direction. In most cases they will be the same for each direction, just swapped.

* Note: xed is graphical Mint Mate editor, use any editor you like.
``` bash
cp configRec.m.example configRec.m
cp configPlay.m.example configPlay.m
xed configRec.m
xed configPlay.m
```