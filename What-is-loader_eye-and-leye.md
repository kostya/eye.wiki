`loader_eye` is just internal server runner, can be used for test eye server, `loader_eye -c CONF -l stdout`

`leye` is local version of eye, which looking for Eyefile. This is usefull when you want to run multiple eye instances for different projects. You should place into your project Eyefile (which should contain config). Then: 
```
cd /project/
leye load
leye info
leye restart all
leye stop all
```

and you would work only with this local eye for that project.
