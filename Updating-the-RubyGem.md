## Overview

The `trusty-cms` Gem is hosted on RubyGems, at (https://rubygems.org/gems/trusty-cms)[https://rubygems.org/gems/trusty-cms].

> [!CAUTION] TODO
> - [ ] Notes on the (GitHub Action)[https://github.com/pgharts/trusty-cms/actions/workflows/gem-push.yml] that automates this workflow


## Before Pushing the Gem

Make sure your changes work!


## Authenticating with Ruby Gems

If this is your first time doing this, you’ll need to authenticate with RubyGems, which will provision an API key and
prompt you to customize your key's access. You will need to enable the following scopes:

 - Index rubygems
 - Push rubygem

```
trusty-cms % gem signin

Enter your RubyGems.org credentials.
Don't have an account yet? Create one at https://rubygems.org/sign_up
Username/email:   suehr_pct
      Password:   

API Key name [THQ-L03163.local-gregsuehr-20260511153013]:   greg-ruby-gems
The default access scope is:
  index_rubygems: y

Do you want to customise scopes? [yN]  y
show_dashboard (exclusive scope, answering yes will not prompt for other scopes) [yN]  y
Signed in with API key: greg-ruby-gems.
```

### Modifying API Key Scopes
**Note:** if you select the wrong scopes for your API key, you can modify these on rubygems.org:

1. Log in on (rubygems.org)[rubygems.org]
2. From your Profile, click "Settings"
3. Scroll down and click "API Keys"

You will see your API key listed along with its current scope. Click "Edit" and select:
 -  Index rubygems
 - Push rubygem


## Pushing the Gem

Once you are authenticated on RubyGems on an account with the proper API access scopes, run the following
to build and push the gem:

1. `gem build`
```
trusty-cms % gem build trusty_cms.gemspec

  Successfully built RubyGem
  Name: trusty-cms
  Version: 7.1.1
  File: trusty-cms-7.1.1.gem
```

2. `gem push`
```
trusty-cms % gem push trusty-cms-7.1.1.gem
Pushing gem to https://rubygems.org...
Successfully registered gem: trusty-cms (7.1.1)
```

3. Verify

After pushing these changes, you'll see the latest trusty-cms version on (https://rubygems.org/gems/trusty-cms)[https://rubygems.org/gems/trusty-cms].

You should also receive and email alerting you (and other Gem maintainers) of the push

> **Gem trusty-cms (7.1.1) pushed to RubyGems.org**
> A gem you have push access to has recently released a new version.
> Gem: trusty-cms (7.1.1)
> Pushed by user: suehr_pct
> Pushed at: Mon, 11 May 2026 19:37:27 +0000
