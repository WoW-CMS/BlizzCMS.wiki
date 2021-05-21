**Q: Why use BlizzCMS Refactor and not Master?**

_A: We are working in this branch more actively to implement SRP6 and the old emulators in a satisfactory way, we are still in alpha and there are bugs._

**Q: Can I still use master?**

_A: Yes, you can continue using BlizzCMS Master, it does not have the updates for SRP6 but it is functional in all its functions._

**Q: The Master branch gives me errors with the installation of migrations**

_A: This is due to the fact that it has not been able to put the module database correctly, it tries to re-install it again and if it persists our team will inform you how to fix it._

**Q: Can BlizzCMS be installed on PHP 8?**

_A: At the moment we are not sure how functional BlizzCMS will be in the new version of PHP, do not install it until we notify you, since our idea would be to upgrade to the new version as soon as possible._

**Q: Is the Laravel version abandoned?**

_A: Yes, the laravel version is currently discontinued._

**Q: What PHP extensions are required for 1.0.7?**

_A: curl - gd2 - mbstring - mysqli - openssl - soap - gmp_

**Q: What version of PHP Support?**

_A: 7.1 or newer is recommended (7.4 recommended)_

**Q: How do I update?**

_A: Save Database.php and your config file. And we recommend deleting the old installation and putting the new one, once done, copy Database.php and fill in BlizzCMS.php with the server data._

**Q: I don't know what SRP6, Hex or other type emulators mean.**

_A: If you use TrinityCore or AzerothCore with the latest revision, surely your accounts database does not already have Sha_pass_hash, in that case you need to use SRP6._

If you use cMangos, then you should use HEX.

If you use a very old one with sha_pass_hash, then use old-trinity.

**Q: Are there themes or modules for BlizzCMS?**

_A: We are not like FusionCMS that has a lot of modifications to add to the CMS, but there are templates for BlizzCMS Master and modules can be developed easily._