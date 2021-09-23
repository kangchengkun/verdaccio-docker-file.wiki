## Our own registry
https://xsnl50f416x.pharma.aventis.com:32260/

### Install packages from our own registry

#### * You can use a custom registry either by setting it globally for all your projects

`npm set registry https://xsnl50f416x.pharma.aventis.com:32260/`


#### * or by using it in command line as an argument --registry in npm temperary (slightly different in yarn)
Npm:

`npm install lodash --registry https://xsnl50f416x.pharma.aventis.com:32260/`

Yarn:

`yarn config set registry https://xsnl50f416x.pharma.aventis.com:32260/`

Choose the packages and install by

`npm install @kangchengkun/helloworld --save`

### Publish your own packages to our own registry 
1. If you are using npmrc to [manage accounts on multiple registries](https://docs.npmjs.com/configuring-your-registry-settings-as-an-npm-enterprise-user#using-npmrc-to-manage-multiple-profiles-for-different-registries), on the command line, switch to the appropriate profile:

`npmrc <profile-name>`

2. On the command line, create a directory for your package:

`mkdir my-test-package`

3. Navigate to the root directory of your package:

`cd my-test-package`

4. If you are using git to manage your package code, in the package root directory, run the following commands, replacing git-remote-url with the git remote URL for your package:

`git init`

`git remote add origin git://git-remote-url`

5. In the package root directory, run the npm init command and pass the scope to the scope flag:

For an organization-scoped package, replace my-org with the name of your organization:

`npm init --scope=@my-org`

For a user-scoped package, replace my-username with your username:

`npm init --scope=@my-username`

6. Respond to the prompts to generate a package.json file. For help naming your package, see "Package name guidelines".

7. Create a README file that explains what your package code is and how to use it.

8. In your preferred text editor, write the code for your package.

9. To publish your private package to the npm registry, run:

`npm publish`

10. To see your private package page, visit `https://xsnl50f416x.pharma.aventis.com:32260/`, replacing package-name* with the name of your package. Private packages will say private below the package name on the npm website.


### Unpublish/Remove packages

Just run `npm unpublish` command to remove it from registry.