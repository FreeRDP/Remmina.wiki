## How to add a submodule 

```
git submodule add git@github.com:FreeRDP/FreeRDP FreeRDP   
cd FreeRDP   
git checkout ed3d9526b2   
cd ..   
git commit -m "Added submodule as ./FreeRDP"  
git push
```

## How to clone
```
git clone git@github.com:FreeRDP/Remmina Remmina
cd Remmina
git submodule init
```