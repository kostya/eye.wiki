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

`leye` honors the following environment variables:
* EYE_HOME
  * Where to put `.eye/` equivalent, `/var/run/eye` if root
  * location of `.eyeconfig`, base eye config settings
* EYE_SOCK
* EYE_PID
* EYE_V 
  * iteration of eye instance to differentiate between multiple leye's on the same node
* EYEFILE
  * The eye config file for this instance.

`leye` expects there to be an eyeconfig at `/etc/eye.conf` if you are executing as `root` or `[ EYE_HOME || HOME ]/.eyeconfig` if any other user.  eyeconfig is required.  What is the difference between EYEFILE and eyeconfig?