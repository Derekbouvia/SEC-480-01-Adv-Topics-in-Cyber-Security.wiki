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
## Deliverable 1.  Try the application out and search for a string of interest.
![](https://github.com/Derekbouvia/SEC-480-01-Adv-Topics-in-Cyber-Security/blob/main/wiki_images/grepper1.png)
