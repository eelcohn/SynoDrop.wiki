```
git clone https://github.com/synocommunity/spksrc.git
git clone https://github.com/eelcohn/SynoTcl.git -b v8.6.6-2-20170427
git clone https://github.com/eelcohn/SynoDrop.git -b v1.6.21-1-20170427
cd ~/spksrc/cross/
rm -rf tcl*
rm -rf eggdrop
mv ~/SynoTcl/cross/tcl* .
mv ~/SynoDrop/cross/eggdrop .
cd ~/spksrc/spk/
rm -rf tcl*
rm -rf eggdrop
mv ~/SynoTcl/spk/tcl/ .
mv ~/SynoDrop/spk/eggdrop/ .
cd ~/spksrc/spk/eggdrop/
make all-supported
```