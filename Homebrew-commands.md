# Homebrew upgrade log

opencv@2 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

If you need to have opencv@2 first in your PATH, run:
  echo 'export PATH="/usr/local/opt/opencv@2/bin:$PATH"' >> /Users/shashankvyas/.bash_profile

For compilers to find opencv@2 you may need to set:
  export LDFLAGS="-L/usr/local/opt/opencv@2/lib"
  export CPPFLAGS="-I/usr/local/opt/opencv@2/include"

For pkg-config to find opencv@2 you may need to set:
  export PKG_CONFIG_PATH="/usr/local/opt/opencv@2/lib/pkgconfig"

==> pipenv
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> tomcat
To have launchd start tomcat now and restart at login:
  brew services start tomcat
Or, if you don't want/need a background service you can just run:
  catalina run
==> node
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> helm
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> subversion
svntools have been installed to:
  /usr/local/opt/subversion/libexec

The perl bindings are located in various subdirectories of:
  /usr/local/opt/subversion/lib/perl5

You may need to link the Java bindings into the Java Extensions folder:
  sudo mkdir -p /Library/Java/Extensions
  sudo ln -s /usr/local/lib/libsvnjavahl-1.dylib /Library/Java/Extensions/libsvnjavahl-1.dylib

Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
