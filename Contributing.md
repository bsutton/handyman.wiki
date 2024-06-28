The HMB project welcomes contributes of any skill set, you don't need to be a developer to get involved there is lots of work to do from writing documentations, filing bugs to help others to use HMB.

To engage with the Project you can raise an [Issue](https://github.com/bsutton/handyman/issues) or open a [Discussion](https://github.com/bsutton/handyman/discussions) thread

# Technology

## Language
HMB is written in the [Dart](https://dart.dev/) programming language using the [Flutter framework](https://flutter.dev/).

This means that HMB runs just about everywhere (with some cavets), iOS, Android, Linux, Windows, MacOs and even web.

You can build HBM using any desktop OS - Linux, Windows or MacOs.
I do most of my development Linux but move to Windows when traveling.

## Database
HBM use the sql3lite database with everything stored locally, the upside is that HMB will work even when you aren't connected.

# Building HMB

Start by forking the HBM repository in GitHub, then clone the repo to your local PC.
* Install [Flutter](https://docs.flutter.dev/get-started/install?gad_source=1&gclid=CjwKCAjwm_SzBhAsEiwAXE2CvwSATHiKAQJASnR5BDXNZJZUeaiIxbiQUyUg9wM-X8BPK1OmppSPuhoCzF4QAvD_BwE&gclsrc=aw.ds)
* Install VS-Code (or an alternate IDE that supports Flutter).
* check the hmb/tool directory for a platform specific setup script and if present run it.



## Tools
The project has a 'hmb/tool' directory you will find a number of scripts designed to help build the project.

* tool/linux_setup.dart - run this if you are working on Linux
* tool/build.dart - run this to build/deploy the project.

# Database Upgrades

To modify the HBM schema create an sql file in `hmb/assets/sql/upgrade_scripts`.
The file must be named `v<nn>.sql` where <nn> is the next number after the largest existing number.

The SQL must use sql3lite's SQL syntax.

Once you have added a new sql script to the above assets folder you need to run:

```hmb\tool\build.dart -a```

This will update the `hmb/assets/sql/upgrade_scripts/upgrade_list.json` to register your new script.
The database upgrade will be applied next time you start HMB.

When we deploy a new version of HMB, starting HMB will upgrade the users version of their database. Depending on how long
since the last update HMB, this may require multiple upgrade scripts to be applied which will be run in numerical order.







