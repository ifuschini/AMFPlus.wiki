**10 minutes**

This is the time u need to install AMF+ from a clear OS.

**Requirement**
What you need before: 

*Install apache webserver 2.0.x or 2.2.x or newer (downloadable from http://httpd.apache.org)

For install you need to have in your machine curl library (downloadable from https://curl.haxx.se/download.html) , here you can found how to install it:

Ubuntu:
<pre style="display: inline-block;">
apt-get install libcurl4-gnutls-dev
</pre>

or 

<pre style="display: inline-block;">
apt-get install libcurl4-openssl-dev 
</pre>

or 

<pre style="display: inline-block;">
sudo aptitude install libcurl-dev
</pre>

CentOS:

<pre style="display: inline-block;">
sudo apt-get install libcurl-dev
</pre>

or

<pre style="display: inline-block;">
sudo apt-get install libcurl4-openssl-dev
</pre>

or

<pre style="display: inline-block;">
sudo apt-get install libcurl4-gnutls-dev
</pre>

or

<pre style="display: inline-block;">
yum install curl-devel
</pre>

**Installation**
Run this command:

<pre style="display: inline-block;">
sh ./install.sh
</pre>

and edit in httpd.conf this parameter:
<pre style="display: inline-block;">
<IfModule mod_amf.c>
   AMFHome /Users/idelfuschini/SVILUPPO_PLUGIN/apache2_dev/Apache2/AMF_Home 
</IfModule>
</pre>

and then start your web server:

<pre style="display: inline-block;">
apachectl start
</pre>
