# Changelog: Policy Verification

## Releases

### 3.0.0, unreleased
- Support Symfony 7 (symfony/config, console and dependency-injection ^6.4 || ^7.0), for Drupal 11.
- Requires PHP 8.1 or later.
- Added return types to PolicyVerificationCommand::configure(), initialize() and execute(). Subclasses that override them must add the same return types.
- execute() now returns Command::SUCCESS.
- config/services.php uses $loader instead of $this, which Symfony 7 no longer supports in PHP config files.
- Fixed explode() deprecation when --data-exclude-output is not given.
- Tests moved to PHPUnit 10.5 / 11.
- 2.x is skipped: the stale 2.x branch predates 1.x.

### 1.2.0, 2023-11-13
- Upgraded symfony/config to ^6.2.
- Upgraded symfony/console to ^6.2.
- Upgraded symfony/dependency-injection to ^6.0.

### 1.1.0, 2022-03-29
- Upgraded Symfony packages to 4.x.

### 1.0.1, 2020-06-30
- Allow passing policies to provide actions. (#9)

### 1.0.0, 2020-02-28
- First stable release.
- Improved performance by not scanning vendor folder recursively search for policy check classes. (#8)

### 1.0.0-beta1, 2019-10-23
- Provide the method `skipCheck()` to be able to skip the policy check to be verified.

### 1.0.0-alpha5, 2019-03-07
- Make the policy check to fail by default if there are no result returned from the check() method.

### 1.0.0-alpha4, 2019-03-01
- Added two new methods to check interface: setResultPassMessage() and setResultFailMessage(). 

### 1.0.0-alpha3, 2019-03-01
- Added new command option data-exclude-output.

### 1.0.0-alpha2, 2019-02-28
- Imeplemented methods for checks requirements verification.

### 1.0.0-alpha1, 2019-02-21
- Initial release.
