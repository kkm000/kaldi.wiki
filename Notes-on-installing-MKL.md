### Ubuntu
```
# cat /etc/os-release
NAME="Ubuntu"
VERSION="18.04.2 LTS (Bionic Beaver)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 18.04.2 LTS"
VERSION_ID="18.04"
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
VERSION_CODENAME=bionic
UBUNTU_CODENAME=bionic
```
```
apt-get update
apt-get install --no-install-recommends --no-install-suggests -y wget apt-transport-https ca-certificates
echo 'deb [signed-by=/usr/share/keyrings/intel-sw-products.gpg] http://apt.repos.intel.com/mkl all main' > /etc/apt/sources.list.d/intel-mkl.list
wget -qO - https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS-2019.PUB | apt-key --keyring /usr/share/keyrings/intel-sw-products.gpg add -

# If apt version <1.2
ln -sf /usr/share/keyrings/intel-sw-products.gpg /etc/apt/trusted.gpg.d/intel-sw-products.gpg
# end if apt

apt-get update
```
### Fedora
```
# cat /etc/os-release
NAME=Fedora
VERSION="29 (Container Image)"
ID=fedora
VERSION_ID=29
VERSION_CODENAME=""
PLATFORM_ID="platform:f29"
PRETTY_NAME="Fedora 29 (Container Image)"
ANSI_COLOR="0;34"
LOGO=fedora-logo-icon
CPE_NAME="cpe:/o:fedoraproject:fedora:29"
HOME_URL="https://fedoraproject.org/"
DOCUMENTATION_URL="https://docs.fedoraproject.org/en-US/fedora/f29/system-administrators-guide/"
SUPPORT_URL="https://fedoraproject.org/wiki/Communicating_and_getting_help"
BUG_REPORT_URL="https://bugzilla.redhat.com/"
REDHAT_BUGZILLA_PRODUCT="Fedora"
REDHAT_BUGZILLA_PRODUCT_VERSION=29
REDHAT_SUPPORT_PRODUCT="Fedora"
REDHAT_SUPPORT_PRODUCT_VERSION=29
PRIVACY_POLICY_URL="https://fedoraproject.org/wiki/Legal:PrivacyPolicy"
VARIANT="Container Image"
VARIANT_ID=container
```
```
dnf -y install 'dnf-command(config-manager)'
dnf config-manager --add-repo https://yum.repos.intel.com/mkl/setup/intel-mkl.repo
dnf -y install intel-mkl-doc
```
### Centos
```
# cat /etc/os-release
NAME="CentOS Linux"
VERSION="7 (Core)"
ID="centos"
ID_LIKE="rhel fedora"
VERSION_ID="7"
PRETTY_NAME="CentOS Linux 7 (Core)"
ANSI_COLOR="0;31"
CPE_NAME="cpe:/o:centos:centos:7"
HOME_URL="https://www.centos.org/"
BUG_REPORT_URL="https://bugs.centos.org/"

CENTOS_MANTISBT_PROJECT="CentOS-7"
CENTOS_MANTISBT_PROJECT_VERSION="7"
REDHAT_SUPPORT_PRODUCT="centos"
REDHAT_SUPPORT_PRODUCT_VERSION="7"
```
```
yum install yum-utils # for yum-config-manager
yum-config-manager --add-repo https://yum.repos.intel.com/mkl/setup/intel-mkl.repo
yum install intel-mkl-doc
```
### OpenSUSE
```
# cat /etc/os-release
NAME="openSUSE Leap"
VERSION="15.0"
ID="opensuse-leap"
ID_LIKE="suse opensuse"
VERSION_ID="15.0"
PRETTY_NAME="openSUSE Leap 15.0"
ANSI_COLOR="0;32"
CPE_NAME="cpe:/o:opensuse:leap:15.0"
BUG_REPORT_URL="https://bugs.opensuse.org"
HOME_URL="https://www.opensuse.org/"
```
```
zypper addrepo https://yum.repos.intel.com/mkl/setup/intel-mkl.repo
zypper --gpg-auto-import-keys install intel-mkl-64bit-2019.2-057
```
## General idea
1. Check, in order, words in `$ID $ID_LIKE`:  
`fedora`: (Fedora is using dnf, alone) dnf if present, else yum  
`suse|opensuse`: (Open or EE): zypper  
`rhel|centos`: (can be RedHat or Centos): yum  
`debian`: (Debian or Ubuntu): apt  
2. Less safe: guess from present PMs. 
 * The problem is multiple may coexist. Maybe the safest is delegate to the user?
 * If only one of {zypper,yum,apt} is detected, we can use it.
 * Another problem is apt can be build with rpm backend, not deb. So for the apt recipe, either
   - check we have apt and dpkg but not rpm, or
   - grep `apt --version` for backends.

**NB:** apt recipe for v<1.2 is different, a single keyring is used. Do we support it? Ubuntu 14.04 is EOL, but Debian 8 is LTS through June 2020.

## Security implications

We import a key for the user to trust. Generally, it's an unsafe operation. We need to know the key is genuine.
 1. Provide a mode for the user to finger the key? Is it the default?
 2. Show the fingerprint in the script, or how to verify we really got the genuine key?
  - I can push a signed commit for the script, and the user will have to pull it and check signature.
  - or I can sign the script itself.
  - and the script will do the verification, *provided the user eyeballs it and trusts it does what it says it does*.
 3. For a ~~paranoid~~ security-conscious person like me, this is important. 
  - But then, I would just do the install manually. Most people do not care, and will find the thing simply confusing.
  - A security-conscious but not very system-level-tech-savvy user? They should exist, these days many OSes encourage regular users harden their systems. So maybe it's not *that* confusing in the end?