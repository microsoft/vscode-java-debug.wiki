# Prerequisite
`java.autobuild.enabled` user setting is not disabled.

# Limitation
The Hot Code Replace feature depends on the underlying JVM interface [VirtualMachine#redefineClasses](https://docs.oracle.com/javase/8/docs/jdk/api/jpda/jdi/com/sun/jdi/VirtualMachine.html#redefineClasses-java.util.Map-), and different JVM implementations will have different limitations. Using a typical oracle JDK as an example, below are the scenarios that Hot Code Replace cannot work:
- Cannot change on the top call stack. 
- Cannot change on the call stack above the native methods.
- Cannot change method names or introduce errors into running code.
- Can change the method body. If succeeded, it will pop into the top most call stack that involving the changed types.

When you see these HCR failures, don't worry. It is safe to continue running the application, but you may notice discrepancies when debugging this application.