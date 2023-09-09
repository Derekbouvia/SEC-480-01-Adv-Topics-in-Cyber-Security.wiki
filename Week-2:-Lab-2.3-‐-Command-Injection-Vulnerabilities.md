# Lab 2.3 - Command Injection Vulnerabilities - Grepper


## Grepper

### Create a new php file called grepper.php with the following contents.  Adjust the source code as necessary to point to your version of rockyou.txt.  This application will allow you to search it for dictionary items.

```
<form id="logform" method="post">
<div>Search Term: <input type="text" name="search"><div>
</select>
<div class="full-width"></br>
  <button type="submit">Search</button>
</div>
</form>
<?php
if(isset($_POST['search'])) {
  $searchterm=$_POST['search'];
  echo "<div>";
  echo "<h1>Searchterm:" . $searchterm . "</h1>";
  echo "</div>";

  echo "<pre>";
  passthru("cat /usr/share/wordlists/rockyou.txt | grep " . $searchterm);
  echo "</pre>";
}
?>
```
-NOTE 

At first when I was trying to access the rockyou.txt file it was not locating it so I used [this resource](https://www.geeksforgeeks.org/how-to-extract-rockyou-txt-gz-file-in-kali-linux/#) to extract the file first so that I could then access it through the ad-hoc web server using the command 

`php -S 127.0.0.1:9000`

-next, I typed 

`127.0.0.1:9000/grepper.php`

into the browser to access the page and typed "derek" into the Search bar. The results are below.

## Deliverable 1.  Try the application out and search for a string of interest.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/grepper1.png)

![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/cjv1.png)

- I decided to use the semi colon after "derek" in the search bar followed by an 

`ip a`

 command to get the following results.

## Deliverable 2.  Figure out how to run commands of your choosing.  Provide a screenshot similar to the one below that shows your application output as well as commands you've snuck in.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/cjv2.png)
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/cjv3.png)

## Deliverable 3.  Write a technical article on command injection.  If you remember sec335, [shellshock](https://en.wikipedia.org/wiki/Shellshock_(software_bug)) was an example of this type of vulnerability.

As seen in this lab command injection is a severe security vulberability. This occurs when applications mishandle user inputs, which can allow attackers to execute unauthorized commands. This vulnerability can lead to systems being compromised or even data breaches to name a few. Using input validation or statement parameters are some ways to prevent these types of vulnerabilities.