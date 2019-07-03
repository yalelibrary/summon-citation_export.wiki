Based on [blacklight-marc deploy locally](https://github.com/yalelibrary/blacklight-marc/wiki/Developing-locally)

Developing the gem locally is a somewhat convoluted process due to the need to point to the local filesystem as well as develop using Vagrant. The following steps seemed to work for me.

* Check out summon-citation_export gem from our repo into your local filesystem:

    * git clone git@github.com:yalelibrary/summon-citation_export.git

You'll want to setup synchronization so your summon-citation_export gem synchronizes with the Vagrant box, which we will then configure to point to the local path so you can test development changes before committing.

 In the local mac directory, cd search-frontend

Edit your Vagrantfile where it sets up synchronized folders:

* config.vm.synced_folder "/local/folder/where/you/cloned/summon-citation_export", "/home/vagrant/summon-citation_export"

You need to reload Vagrant in order for changes to be reflected:
* vagrant reload
* SSH into Vagrant:
* vagrant ssh
* CD into search-frontend project path:
* cd search-frontend

Use bundle config to point to local version of the Vagrant-synced folder from earlier:

* bundle config local.summon-citation_export /home/vagrant/summon-citation_export

You need to point your Gemfile to the remote repo and then whatever git branch you're using locally: 

* gem 'summon-citation_export', github: 'yalelibrary/summon-citation_export', branch: 'your-feature-branch'

* Run bundle install to make sure it points to right location

Once you're done debugging/testing, push up to the repository, you'll want to disable the bundle config so it points to the proper location:

* bundle config --delete local.summon-citation_export

Finally, point your Gemfile to the branch to verify that it works as expected:

* `gem 'summon-citation_export', github: 'yalelibrary/summon-citation_export', branch: 'your-feature-branch'

Once you've tested it, you should be okay to do a pull request back to the test branch for code review.

Documentation for how to use the bundle config was taken from here: https://rossta.net/blog/how-to-specify-local-ruby-gems-in-your-gemfile.html