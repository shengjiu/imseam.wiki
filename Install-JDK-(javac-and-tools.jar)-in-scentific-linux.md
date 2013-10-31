You actually just need to install java-[version]-openjdk-devel, because the base package doesn't include compilers or other developer tools.

1. yum list -- will find the available java devel package

2. yum install java-[version]-openjdk-devel-i686