## Step by step

### Add ownCloud repository for Ubuntu 22.04

**Description**: Run this command

**Command**: <pre><code class="language-bash">```bash echo 'deb http://download.opensuse.org/repositories/isv:/ownCloud:/server:/10/Ubuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/isv:ownCloud:server:10.list ```</code></pre>

***

### Add repository key

**Description**: Run the command

**Command**: 
<pre>curl -fsSL https://download.opensuse.org/repositories/isv:ownCloud:server:10/Ubuntu_22.04/Release.key | \
gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/isv_ownCloud_server_10.gpg > /dev/null </code></pre>

***

### Update and install ownCloud

**Description**: Run the command

**Command**:
<pre>sudo apt update
sudo apt install owncloud-complete-files </code></pre>

***

## Challenges
Text

***
