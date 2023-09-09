# Lab 2.2 - File Inclusion Vulnerabilities
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/FI1.png)
## Local File Include (LFI) setup
- Create a directory on kali like ~/sec335/file-inclusion
- Create the following index.php file

```
<a href="index.php?page=page1.html"><button>page1</button></a><br/>
<a href="index.php?page=page2.html"><button>page2</button></a><br/>
<a href="index.php?page=page3.html"><button>page3</button></a><br/>
<?php
$page = $_GET['page'];
echo "<div>";
if(isset($page))
{
  
  include("$page");
}
else
{
  echo "<p>select a page</p>";
}
echo "</div";
?>
```
- Create page1.html,page2.html,page3.html each with arbitrary content of your choice

## php -S

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s.png)
- Run your php server like so:
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s2.png)
- Interact with the insecure php code by selecting buttons
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s3.png)

## Deliverable 1.  See if you can display kali's /etc/passwd.  Provide a screenshot that shows the url used as well as output similar to the content below.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/etcpasswd.png)
## Deliverable 2.  Figure out how to display the file that shows the current version of linux. OR display the php code associated with index.php.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s4.png)

## RFI
PHP has clamped down on enabling remote file includes.  Depending on the version and the settings in your php.ini file, this may be a possibility.  In this example, we've exposed rfi.html via a python webserver on 8000.  The following screenshot shows the attempt.

- Create a file called rfi.html in your file-inclusion directory.
- Make a copy of php.ini and put it in your file-inclusion directory

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s5.png)

- Modify the copied php.ini file so that the pictured flag is turn On

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s6.png)

- Restart the local php server with the following switches

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s7.png)

## Deliverable 3.  Figure out how to include rfi.html as shown below.  Provide a screenshot that shows this.

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s8.png)

## Deliverable 4.  Figure out how to include a rfi.php that executes a single command of your choice.  The example executes ifconfig.

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/php-s9.png)