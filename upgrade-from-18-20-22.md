I upgraded the system from 18 to 20.
with three commands sudo apt update, upgrade, dist upgrade,
the difference is that dist-upgrade does the same thing as upgrade plus performs a "smart" version conflict resolution on packages.

![servscrin](https://github.com/ZloyShadow/LessonProjectPythonIvan/assets/97873874/1e6b1f0d-95f2-4bd8-bb2f-35238e6d5d3d)

after rebooting (reboot)

![Screenshot_7](https://github.com/ZloyShadow/LessonProjectPythonIvan/assets/97873874/f8af4695-01f6-4b19-b025-33e6f4a09afe)
 
and get a new version
![Screenshot_8](https://github.com/ZloyShadow/LessonProjectPythonIvan/assets/97873874/40cf2f91-2116-4bb1-b85c-d2bdbe03c042)

before the next update, I received a notification

please install all avialible updates for your reliases before upgrading

fixed it by clearing the cache and updating all packages again

clearing cache command 1.apt clean 2.apt autoclean

Then there were also problems in third-party repositories and had to manually prescribe them

![Screenshot_11](https://github.com/ZloyShadow/LessonProjectPythonIvan/assets/97873874/64bdbcb7-1ed7-4eb4-ad93-33b9a811f265)
and then everything updated