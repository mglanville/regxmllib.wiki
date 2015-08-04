To build `regxmllib.jar` (on Ubuntu 14.04.2 LTS):

```
sudo apt-get update
sudo apt-get install git openjdk-7-jre-headless openjdk-7-jdk ant
git clone https://github.com/sandflow/regxmllib.git
cd regxmllib/regxmllib
git checkout origin/1.0.x
ant -Dplatforms.JDK_1.7.home=/usr/lib/jvm/java-7-openjdk-amd64 jar
```

You'll now find the jar in `dist/regxmllib.jar`.

Notes:

1. checking out the remote branch will leave you in 'detached HEAD' state - I think that's fine for a server that's only really interested in reading from the remote. If you'd rather, you can add `-b` to that command to create a local branch.