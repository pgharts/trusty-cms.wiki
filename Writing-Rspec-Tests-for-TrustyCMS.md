Thanks for your help in bringing TrustyCMS's code coverage up! 

TrustyCMS is a fork of the popular CMS and Rails engine, [Radiant CMS](https://github.com/radiant/radiant). Since Radiant has not been updated since Rails 2, the Pittsburgh Cultural Trust forked the repo and brought it up to date so it can be used to power our ticketing and festival sites. 

The test suite needed to be restarted in TrustyCMS. We use Rspec, FactoryGirl and are hooked into TravisCI to run the test suite on every pull request. We also are integrated with CodeClimate so that we can keep the integrity of the code high. 

Your task, should you choose to accept it, is to take Radiant's tests and transfer them over the TrustyCMS. We're especially interested in the model and controller tests. Do note that anywhere you see "Radiant", it should be translated to "TrustyCms". 

Suggested Tools: 

* MySQL
* rvm

You will want to branch off from Master, write tests, run them locally and then submit pull requests. The Pittsburgh Cultural Trust team will review them within 3 business days. TravisCI must pass in order for us to accept the PR. We ask that you do not modify any of the application code, just the code in the spec folder. 

Since Trusty is a Rails Engine and can't be run on its own, you can create your own instance of it by following [these instructions](https://github.com/pgharts/trusty-cms/blob/master/INSTALL.md).

When you submit a pull request, please indicate the current code coverage %, using a tool like the Simplecov gem. 

Thanks again for your help!





