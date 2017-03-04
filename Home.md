====== IPplan ======
IPplan is a free (GPL), web based, multilingual, TCP IP address management (IPAM) software and tracking tool written in [[http://www.php.net|php 4]], simplifying the administration of your IP address space. IPplan goes beyond TCPIP address management including DNS administration, configuration file management, circuit management (customizable via templates) and storing of hardware information (customizable via templates). IPplan can handle a single network or cater for multiple networks and customers with overlapping address space. Makes managing ip addresses and managing ip address space simple and easy! 

How are people using IPplan? Read user [[testimonials]]. Thanks also go to the
following - [[credits]].

Need to contact us? Email to ipplan at gmail.com

===== Download =====
Stable and BETA versions of IPplan can be downloaded at [[http://sourceforge.net/project/showfiles.php?group_id=32122|Sourceforge]]. The release notes for the latest
version can be seen at the IPplan [[http://sourceforge.net/project/shownotes.php?release_id=74941|project homepage]].

The latest development CVS snapshot can be downloaded [[http://iptrack.sourceforge.net/ipplan.tar.gz|here]] and you can see what we have been working on [[http://iptrack.cvs.sourceforge.net/*checkout*/iptrack/ipplan/CHANGELOG|here]].
The latest [[IPplanAPI]] can be downloaded [[http://sourceforge.net/project/showfiles.php?group_id=32122|here]] - you will find a sample whois server in the API examples directory.

Contributed packages (unsupported):\\ 
 [[https://admin.fedoraproject.org/updates/ipplan|Fedora]]\\ 
 [[ftp://ftp.freebsd.org/pub/FreeBSD/ports/packages/net-mgmt/|FreeBSD Port]]\\ 
 [[http://packages.debian.org/unstable/web/ipplan/|Debian]]\\ 
 [[ftp://ftp.sunet.se/pub/Linux/distributions/mandrakelinux/devel/cooker/sparc/media/contrib/|Mandrake RPM]]\\ 
 [[http://bugs.gentoo.org/show_bug.cgi?id=177666|Gentoo ebuild information]]\\ 
 [[http://rpmfind.net/linux/rpm2html/search.php?query=ipplan&submit=Search+...|Other RPM based builds]]\\ 

The main Sourceforge page can be found [[http://sourceforge.net/projects/iptrack|here]]

===== Current functionality =====

IPplan works with many databases and has been tested with MySQL, Postgress and
Oracle. MSSQL is also known to work as will most other databases, even though
they have not been directly tested against IPplan. IPplan will work on any operating system
that can run the php language and supports one of the above databases. See the
[[http://iptrack.sourceforge.net/documentation|documentation]] for further details.

The main features are:


  * support for IPv6 (currently in BETA from version 6.00-BETA1)

  * internationalization

  * importing network definitions from routing tables

  * importing definitions from TAB delimited files and NMAP's XML format

  * multiple administrators with different access profiles (per group, allowing access per customer, per network etc.)

  * define address space authority boundaries per group

  * finding free address space across a range

  * split and join networks to make them smaller and larger - ip definitions remain intact

  * display overlapping address space between networks


  * search capabilities

  * an audit log

  * statistics

  * keeping track of and sending SWIP/RIPE/APNIC registrar information

  * DNS administration (forward and reverse zones, import existing zones via zone transfer)

  * template system to extend IPplan to contain site specific information like circuit data, host configuration data, asset information

  * device configuration file management

  * link addresses together via pointers - ideal for NAT

  * external stylesheet to change display look

  * triggers - every user event can call a user defined function - useful to execute backend DNS scripts

  * external poller - scan subnets for active addresses to gather usage statistics

  * IP address request system - allows users to request static IP addresses from the database


Two authentication methods are available - either IPplan's own internal authentication scheme, or alternatively make use of any external Apache authentication module. This includes single sign on systems like SiteMinder or your own scheme based on LDAP, or any other Apache compatible system. 

Looking for a whois server that works with IPplan - you will find one in the
[[IPplanAPI]] package. Using the API you can build DHCP configs, and build all
kinds of custom applications for your site by reading data out of the IPplan
database.

===== Documentation =====
Online, browsable documentation for the IP address management suite can be found 
[[http://iptrack.sourceforge.net/documentation|here]]. Looking for a
[[http://iptrack.sourceforge.net/documentation/README.html|single page]] printable version? 
Detailed installation instructions are included as INSTALL files with the downloaded package. 
Before installing, review the application 
[[http://iptrack.sourceforge.net/documentation/requirements.html|requirements]].

A screenshot based tutorial can be found 
[[http://www.openmaniak.com/ipplan.php|here]].

===== Screenshots =====
See the [[screenshots]] page for more.

===== Frequently asked questions (FAQ) =====
See the [[faq]] page for more.

----

<html>
<a href="http://sourceforge.net/projects/iptrack"><img src="http://sflogo.sourceforge.net/sflogo.php?group_id=32122&amp;type=12" width="120" height="30" alt="Get IPplan IP address management system at SourceForge.net. Fast, secure and Free Open Source software downloads" /></a>
</html>
