I can't get the `build-regxml-dict` build target to work. Even though `ant` reports "BUILD SUCCESSFUL", I also get a bunch of errors about a missing class:

```
build-regxml-dict:
     [java] javax.xml.bind.JAXBException
     [java]  - with linked exception:
     [java] [java.lang.ClassNotFoundException: com.sun.xml.internal.bind.v2.ContextFactory]
     [java] 	at org.apache.tools.ant.taskdefs.ExecuteJava.execute(ExecuteJava.java:194)
     [java] 	at org.apache.tools.ant.taskdefs.Java.run(Java.java:771)
     [java] 	at org.apache.tools.ant.taskdefs.Java.executeJava(Java.java:221)
     [java] 	at org.apache.tools.ant.taskdefs.Java.executeJava(Java.java:135)
     [java] 	at org.apache.tools.ant.taskdefs.Java.execute(Java.java:108)
     [java] 	at org.apache.tools.ant.UnknownElement.execute(UnknownElement.java:292)
     [java] 	at sun.reflect.GeneratedMethodAccessor4.invoke(Unknown Source)
     [java] 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
     [java] 	at java.lang.reflect.Method.invoke(Method.java:606)
     [java] 	at org.apache.tools.ant.dispatch.DispatchUtils.execute(DispatchUtils.java:106)
     [java] 	at org.apache.tools.ant.Task.perform(Task.java:348)
     [java] 	at org.apache.tools.ant.Target.execute(Target.java:435)
     [java] 	at org.apache.tools.ant.Target.performTasks(Target.java:456)
     [java] 	at org.apache.tools.ant.Project.executeSortedTargets(Project.java:1393)
     [java] 	at org.apache.tools.ant.Project.executeTarget(Project.java:1364)
     [java] 	at org.apache.tools.ant.helper.DefaultExecutor.executeTargets(DefaultExecutor.java:41)
     [java] 	at org.apache.tools.ant.Project.executeTargets(Project.java:1248)
     [java] 	at org.apache.tools.ant.Main.runBuild(Main.java:851)
     [java] 	at org.apache.tools.ant.Main.startAnt(Main.java:235)
     [java] 	at org.apache.tools.ant.launch.Launcher.run(Launcher.java:280)
     [java] 	at org.apache.tools.ant.launch.Launcher.main(Launcher.java:109)
     [java] Caused by: javax.xml.bind.JAXBException
     [java]  - with linked exception:
     [java] [java.lang.ClassNotFoundException: com.sun.xml.internal.bind.v2.ContextFactory]
     [java] 	at javax.xml.bind.ContextFinder.newInstance(ContextFinder.java:227)
     [java] 	at javax.xml.bind.ContextFinder.find(ContextFinder.java:445)
     [java] 	at javax.xml.bind.JAXBContext.newInstance(JAXBContext.java:637)
     [java] 	at javax.xml.bind.JAXBContext.newInstance(JAXBContext.java:584)
     [java] 	at com.sandflow.smpte.register.ElementsRegister.fromXML(ElementsRegister.java:118)
     [java] 	at com.sandflow.smpte.tools.XMLRegistersToDict.main(XMLRegistersToDict.java:82)
     [java] 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
     [java] 	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
     [java] 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
     [java] 	at java.lang.reflect.Method.invoke(Method.java:606)
     [java] 	at org.apache.tools.ant.taskdefs.ExecuteJava.run(ExecuteJava.java:217)
     [java] 	at org.apache.tools.ant.taskdefs.ExecuteJava.execute(ExecuteJava.java:152)
     [java] 	... 20 more
     [java] Caused by: java.lang.ClassNotFoundException: com.sun.xml.internal.bind.v2.ContextFactory
     [java] 	at org.apache.tools.ant.AntClassLoader.findClassInComponents(AntClassLoader.java:1366)
     [java] 	at org.apache.tools.ant.AntClassLoader.findClass(AntClassLoader.java:1315)
     [java] 	at org.apache.tools.ant.AntClassLoader.loadClass(AntClassLoader.java:1074)
     [java] 	at java.lang.ClassLoader.loadClass(ClassLoader.java:358)
     [java] 	at javax.xml.bind.ContextFinder.safeLoadClass(ContextFinder.java:563)
     [java] 	at javax.xml.bind.ContextFinder.newInstance(ContextFinder.java:225)
     [java] 	... 31 more
     [java] Java Result: -1
```

The alternative method for building the dicts using the jar, does work:

```
user@host:~/regxmllib/regxmllib$ java -cp dist/regxmllib.jar com.sandflow.smpte.tools.XMLRegistersToDict -e ../input/xml-registers/Elements.xml  -l ../input/xml-registers/Labels.xml -g ../input/xml-registers/Groups.xml -t ../input/xml-registers/Types.xml  ../output/regxml-dicts/
```