REF: https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/

Disclaimer: the title is slightly hyperbolic, there are other proven solutions
to the problem. I do think the technique below is very elegant though.</p>

<p>Recently I read about this amazing technique in an <a href="https://news.ycombinator.com/item?id=11070797">Hacker News
thread</a> on people&#39;s solutions to
store their <a href="https://en.wikipedia.org/wiki/Dot-file">dotfiles</a>. User <code>StreakyCobra</code> <a href="https://news.ycombinator.com/item?id=11071754">showed his elegant
setup</a> and ... It made so much
sense! I am in the process of switching my own system to the same technique.
The only pre-requisite is to install <a href="https://www.atlassian.com/git/">Git</a>. </p>
<p>In his words the technique below requires:</p>
<blockquote>
<p>No extra tooling, no symlinks, files are tracked on a version control system,
you can use different branches for different computers, you can replicate you
configuration easily on new installation.</p>
</blockquote>
<p>The technique consists in storing a <a href="http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/">Git bare repository</a> in a &quot;<em>side</em>&quot;
folder (like <code>$HOME/.cfg</code> or <code>$HOME/.myconfig</code>) using a specially crafted
alias so that commands are run against that repository and not the usual <code>.git</code>
local folder, which would interfere with any other Git repositories around.</p>
<h2 id="starting-from-scratch">Starting from scratch</h2>
<p>If you haven&#39;t been tracking your configurations in a Git repository before,
you can start using this technique easily with these lines:</p>
<pre><code class="lang-bash">git init --bare $HOME/.cfg
alias config=&#39;/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME&#39;
config config --local status.showUntrackedFiles no
echo &quot;alias config=&#39;/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME&#39;&quot; &gt;&gt; $HOME/.bashrc</code></pre>
<ul>
<li>The first line creates a folder <code>~/.cfg</code> which is a <a href="http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/">Git bare repository</a>
that will track our files.</li>
<li>Then we create an alias <code>config</code> which we will use instead of the regular
<code>git</code> when we want to interact with our configuration repository.</li>
<li>We set a flag - local to the repository - to hide files we are not explicitly
tracking yet. This is so that when you type <code>config status</code> and other
commands later, files you are not interested in tracking will not show up as
<code>untracked</code>.</li>
<li>Also you can add the alias definition by hand to your <code>.bashrc</code> or use the
the fourth line provided for convenience.</li>
</ul>
<p>I packaged the above lines into a <a href="https://bitbucket.org/snippets/nicolapaolucci/ergX9">snippet</a> up on Bitbucket and linked it
from a short-url. So that you can set things up with:</p>
<pre><code class="lang-bash">curl -Lks http://bit.do/cfg-init | /bin/bash</code></pre>
<p>After you&#39;ve executed the setup any file within the <code>$HOME</code> folder can be
versioned with normal commands, replacing <code>git</code> with your newly created
<code>config</code> alias, like:</p>
<pre><code class="lang-bash">config status
config add .vimrc
config commit -m &quot;Add vimrc&quot;
config add .bashrc
config commit -m &quot;Add bashrc&quot;
config push</code></pre>
<h2 id="install-your-dotfiles-onto-a-new-system-or-migrate-to-this-setup-">Install your dotfiles onto a new system (or migrate to this setup)</h2>
<p>If you already store your configuration/dotfiles in a <a href="https://www.atlassian.com/git/">Git repository</a>, on a
new system you can migrate to this setup with the following steps:</p>
<ul>
<li><p>Prior to the installation make sure you have committed the alias to your
<code>.bashrc</code> or <code>.zsh</code>:</p>
<pre><code class="lang-bash">alias config=&#39;/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME&#39;</code></pre>
</li>
<li><p>And that your source repository ignores the folder where you&#39;ll clone it, so
that you don&#39;t create weird recursion problems:</p>
<pre><code class="lang-bash">echo &quot;.cfg&quot; &gt;&gt; .gitignore</code></pre>
</li>
<li><p>Now clone your dotfiles into a <a href="http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/">bare</a> repository in a <em>&quot;dot&quot;</em> folder of your
<code>$HOME</code>:</p>
<pre><code class="lang-bash">git clone --bare &lt;git-repo-url&gt; $HOME/.cfg</code></pre>
</li>
<li><p>Define the alias in the current shell scope:</p>
<pre><code class="lang-bash">alias config=&#39;/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME&#39;</code></pre>
</li>
<li><p>Checkout the actual content from the bare repository to your <code>$HOME</code>:</p>
<pre><code class="lang-bash">config checkout</code></pre>
</li>
<li><p>The step above might fail with a message like:</p>
<pre><code class="lang-bash">error: The following untracked working tree files would be overwritten by checkout:
    .bashrc
    .gitignore
Please move or remove them before you can switch branches.
Aborting</code></pre>
<p>This is because your <code>$HOME</code> folder might already have some stock
configuration files which would be overwritten by Git. The solution is simple:
back up the files if you care about them, remove them if you don&#39;t care. I
provide you with a possible rough shortcut to move all the offending files
automatically to a backup folder:</p>
<pre><code>mkdir -p .config-backup &amp;&amp; \
config checkout 2&gt;&amp;1 | egrep &quot;\s+\.&quot; | awk {&#39;print $1&#39;} | \
xargs -I{} mv {} .config-backup/{}</code></pre>
</li>
<li><p>Re-run the check out if you had problems:</p>
<pre><code class="lang-bash">config checkout</code></pre>
</li>
<li><p>Set the flag <code>showUntrackedFiles</code> to <code>no</code> on this specific (local) repository:</p>
<pre><code class="lang-bash">config config --local status.showUntrackedFiles no</code></pre>
</li>
<li><p>You&#39;re done, from now on you can now type <code>config</code> commands to add and update
your dotfiles:</p>
<pre><code class="lang-bash">config status
config add .vimrc
config commit -m &quot;Add vimrc&quot;
config add .bashrc
config commit -m &quot;Add bashrc&quot;
config push</code></pre>
</li>
</ul>
<p>Again as a shortcut not to have to remember all these steps on any new machine
you want to setup, you can create a simple script, <a href="https://bitbucket.org/snippets/nicolapaolucci/7rE9K">store it as Bitbucket
snippet</a> like I did, <a href="http://bit.do">create a short url</a> for it and call it like this:</p>
<pre><code class="lang-bash">curl -Lks http://bit.do/cfg-install | /bin/bash</code></pre>
<p>For completeness this is what I ended up with (tested on many freshly minted
<a href="http://www.alpinelinux.org/">Alpine Linux</a> containers to test it out):</p>
<pre><code class="lang-bash">git clone --bare https://bitbucket.org/durdn/cfg.git $HOME/.cfg
function config {
   /usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME $@
}
mkdir -p .config-backup
config checkout
if [ $? = 0 ]; then
  echo &quot;Checked out config.&quot;;
  else
    echo &quot;Backing up pre-existing dot files.&quot;;
    config checkout 2&gt;&amp;1 | egrep &quot;\s+\.&quot; | awk {&#39;print $1&#39;} | xargs -I{} mv {} .config-backup/{}
fi;
config checkout
config config status.showUntrackedFiles no</code></pre>
<h2 id="wrapping-up">Wrapping up</h2>
<p>I hope you find this technique useful to track your configuration. If you&#39;re
curious, <a href="https://bitbucket.org/durdn/cfg.git">my dotfiles live here</a>. Also please do stay connected by following

