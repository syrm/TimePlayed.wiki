This section will explain you how to host the bot yourself.
<h2>Table of Contents</h2>
<table>
  <ul>
    <li><a href="#disclaimer">Disclaimer</a></li>
    <li><a href="#download">Downloading the bot and dependencies</a></li>
    <li><a href="#dependencies">Downloading dependencies</a></li>
    <li><a href="#keys">Creating keys.json</a></li>
    <li><a href="#database">Setting up your database</a></li>
    <li><a href="#starting-inviting">Starting/Inviting the bot</a></li>
    <li><a href="#premium">Adding premium server(s)</a></li>
  </ul>
</table>

<h2 id="disclaimer">Disclaimer</h2>
Be aware that you will need some experience with MySQL and your provided hosting operating system to be able to complete this process. <strong>You</strong> are responsible for any security issues or data leaks and you are not allowed to abuse the users logging time in any way. I am only providing you the code to log users' playtime, you are responsible for the data and privacy of your users. You are also <strong>not</strong> allowed to make this bot public or uploading my bot to any Discord bots spreading website. It is meant for private use only, if you would like to manage your own data.


<h2 id="download">Downloading</h2>
<ol>
<li>If not already installed, <a href="https://git-scm.com/downloads">install Git</a> on your computer</li>
<li>Open your (git) command line, and enter the directory you would like to install the bot in (most commonly using <code>cd (folder name)</code>)</li>
<li>Run the command <code>git clone https://github.com/xVaql/TimePlayed.git</code></li>
</ol>
Now you've downloaded the bot code. You will however need a few more dependencies to get the bot started.
<h2 id="dependencies">Downloading dependencies</h2>
<ol>
<li>If not already installed, <a href="https://nodejs.org/en/download/">install Node.JS</a> on your computer</li>
<li>Open the command line and enter the directory the bot is installed in (dir should be named TimePlayed) and run the following command: <code>npm install discord.js mysql fast-levenshtein</code></li>
</ol>
That's it for installing the dependencies. Now you'll have to create keys.json.


<h2 id="keys">Creating keys.json</h2>
<ol>
<li>Open your file explorer and enter the directory the bot is installed in</li>
<li>Create a file named keys.json</li>
<li>Edit the file using your favorite text editor</li>
<li>Copy and paste the following text into your file:
<pre><code>
{
    "beta": false,
    "self-host": true,
    "botToken": "(bot-token)",
    "mysqlhost": "127.0.0.1",
    "mysqlpasswd": "(database-password)",
    "mysqlusername": "root"
}
</code></pre></li>
<li>Go to <a href="https://discordapp.com/developers/applications/">Discord Developers</a>, log in to your Discord account and create a new app</li>
<li>In the app, go to the <code>bot</code> page and create a bot user for your application</li>
<li>Uncheck the <code>Public Bot</code> option</li>
<li>At the bot page, click on <code>Click to Reveal Token</code> and copy the token</li>
<li>In keys.json, replace <code>(bot-token)</code> with your bot's token</li>
</ol>
That's it for now, the MySQL keys will be explained later


<h2 id="database">Setting up your database</h2>
<ol>
<li>If not already installed, <a href="https://dev.mysql.com/downloads/mysql/">install MySQL</a> on your computer (if on Linux, you can run <code>sudo apt-get install mysql-server</code> to install MySQL)</li>
<li>Follow the setup process, make sure to choose a strong password, most of the default settings will be fine</li>
<li>Make sure the database is running</li>
<li>Open your MySQL command line and run the following command: <code>CREATE DATABASE timeplayed;</code></li>
<li>Open your (MySQL) command line, enter the bot directory, run the following command: <code>mysqldump -u root -p timeplayed < structure.sql</code> and enter your root password you have set while setting up MySQL</li>
<li>Go back to editing your keys.json and replace <code>(database-password)</code> with the root password of your MySQL database</li>
</ol>
That's it for setting up the database, now you can start and invite your bot
<h2 id="starting-inviting">Starting/Inviting the bot</h2>
<ol>
<li>Go to the command line and enter the bot's directory</li>
<li>Run the following command to start the bot: <code>node bot.js</code>. This is your startup script, whenever you restart your computer you will have to run this command again to start the bot</li>
Now we're going to invite the bot
<li>Go back to <a href="https://discordapp.com/developers/applications/">Discord Developers</a>, click on your app and copy your bot's client ID</li>
<li>Replace <code>(CLIENT_ID)</code> with the ID you just copied in the following link: <code>https://discordapp.com/oauth2/authorize?client_id=(CLIENT_ID)&scope=bot&permissions=268708928</code></li>
<li>Copy and paste the link into your browser and invite your bot</li>
</ol>

<h2 id="premium">Adding premium server(s)</h2>
<ol>
<li>If not already enabled, <a href="https://www.youtube.com/watch?v=mqTNGiSSadE">enable Developer Mode</a> in Discord</li>
<li>Right click on the server icon you would like to make premium, and click <code>Copy ID</code></li>
<li>Go to your MySQL command line and run the following command: <code>INSERT INTO premium (guildID) VALUES ("(ID)")</code> while replacing <code>(ID)</code> with your server's id
Repeat step 2 and 3 to add another premium server
</ol>

That should be it! If everything went right, you should now be able to run TimePlayed commands in your server, and enjoy premium features.
If you experienced any trouble during this tuturial, please let me know in my <a href="http://support.timeplayed.xyz">support server</a> and I will help you whenever I can.