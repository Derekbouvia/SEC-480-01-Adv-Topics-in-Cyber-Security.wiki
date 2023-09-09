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