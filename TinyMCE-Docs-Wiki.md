## Initialization Error Handling 

Help with issues setting up the docs repo locally.  

### Ubuntu

This section handles the initialization errors on Ubuntu.

If you get this error when running `init.sh`:

> An error occurred while installing json (2.0.2), and Bundler cannot continue.
  Make sure that `gem install json -v '2.0.2'` succeeds before bundling.

When you run `sudo gem install json -v '2.0.2'` as indicated, if this error is found:

> ERROR:  Error installing json:
> ERROR: Failed to build gem native extension.
  current directory: /var/lib/gems/2.3.0/gems/json-2.0.2/ext/json/ext/generator
  /usr/bin/ruby2.3 -r ./siteconf20170116-6174-1d8kq6j.rb extconf.rb
  mkmf.rb can't find header files for ruby at /usr/lib/ruby/include/ruby.h

Then you install `sudo apt-get install ruby-dev`.

You probably also need to run `sudo apt-get install zlib1g-dev` before `sudo gem install nokogiri`.