##Setting up Mapper
Because many of the dependencies for mapper are preinstalled on the CSG machines, you have to do less work to get mapper running.  These instructions do not require super-user privileges. Open up a terminal window and type in these commands to set up mapper.  You may, and should, copy and paste this into the command line.  

```
git clone https://github.com/timothy-mcroy/mapper/
cd mapper/cmappertools
python setup.py install --user
cd ../..
wget https://pypi.python.org/packages/source/f/fastcluster/fastcluster-1.1.13.tar.gz
tar -xf fastcluster-1.1.13.tar.gz
cd fastcluster-1.1.13
python setup.py install --user
cd ..
rm -f fastcluster-1.1.13.tar.gz
rm -rf fastcluster-1.1.13/
echo "done"
```

If this is your first time using mapper, try out the GUI with 
```python mapper/bin/MapperGUI.py```

Otherwise, head over to [this introduction to using mapper in a program](https://github.com/timothy-mcroy/mapper/wiki/Using-mapper-on-the-command-line)