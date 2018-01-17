OpenWrt 빌드 시스템은 OpenWrt Linux 배포 용 [빌드 시스템](https://en.wikipedia.org/wiki/Toolchain)입니다. OpenWrt 빌드 시스템은 GNU / Linux, BSD 또는 MacOSX 운영 체제에서 작동합니다. 대소 문자를 구별하는 파일 시스템이 필요합니다.

독립 실행 형 설치 또는 가상 환경 (VMware 또는 Qemu)에서 실행되는 GNU / Linux 배포판 (Debian)을 사용하는 것이 좋습니다.

Ubuntu는 공식적으로 지원되는 환경이 아니지만 좋은 빌드를 생성하는 것으로 보입니다. Cygwin (Windows)은 파일 시스템에서 대소 문자가 구분되지 않기 때문에 지원되지 않습니다.

이전 Buildroot 버전, 오래된 GNU / Linux 변형에 대한 오래된 정보는 다음 위치에 보관됩니다. buildroot.exigence.old

일반적인 문제의 경우 벤치 마크, 일반적인 최적화는 [development](https://wiki.openwrt.org/doc/faq/development)을 참조하십시오.

## Prerequisites

설치 가능한 OpenWrt 펌웨어 이미지 파일을 생성하려면. 8MB가 필요합니다.

* ca. OpenWrt 빌드 시스템 용 200MB 하드 디스크 공간
* ca. OpenWrt 빌드 시스템 + OpenWrt 피드 용 300MB의 하드 디스크 공간
* ca. OpenWrt 피드에서 빌드하는 동안 다운로드 한 소스 패키지에 2.1GB의 하드 디스크 공간
* ca. OpenWrt를 빌드 (즉, 크로스 컴파일)하고 펌웨어 파일을 생성하기 위해 3-4 GB의 하드 디스크 여유 공간
<br>

* ca. Openwrt를 빌드하려면 1 ~ 4GB의 RAM이 필요합니다. (x86의 img에는 ​​4GB RAM이 필요합니다)

## GNU / Linux에서 설치 절차
[→Procedure on ~BSD](https://wiki.openwrt.org/doc/howto/buildroot.exigence.bsd) / [→Procedure on MAC OS X](https://wiki.openwrt.org/doc/howto/buildroot.exigence.macosx)

1. 루트가 아닌 사용자로 모든 것을 수행하세요
2. <buildsystem root> 디렉토리에있는 모든 OpenWrt 빌드 시스템 명령을 실행하세요 ~ / openwrt / trunk /
3. 전체 경로에 공백이있는 디렉토리에는 빌드하지 마세요.
4. 루트 사용자가 아닌 OpenWrt를 다운로드 한 디렉토리의 소유권을 변경하세요 (sudo chown -R user : user / openwrt /).

***

1. git을 설치하면 OpenWrt 소스 코드를 편리하게 다운로드하고 크로스 컴파일 과정을 수행하는 도구를 빌드 할 수 있습니다.
<pre>sudo apt-get update <br>
sudo apt-get install git-core build-essential libssl-dev libncurses5-dev unzip gawk zlib1g-dev </pre>
일부 피드는 git에서는 사용할 수 없지만 subversion (short : svn) 또는 mercurial을 통해서만 사용할 수 있습니다. 소스 코드를 얻으려면 svn과 mercurial도 설치해야합니다. 
<pre>sudo apt-get install subversion mercurial</pre>
* 빌드 도구에 대한 정보는 [make](http://man.cx/make)와 [build-essential](http://packages.debian.org/wheezy/build-essential)을 참조하십시오.
* 깃에 대한 정보는 [git (7)](http://man.cx/git%287%29)을 참조하십시오.
* Subversion 도구에 대한 자세한 내용은 [svn](http://man.cx/svn) 및 [subversion 설명서 (여러 언어)](http://svnbook.red-bean.com/index.en.html)를 참조하십시오.

2. OpenWrt bleeding edge (트렁크 버전)를 git으로 다운로드하십시오 (자세한 내용은 [다운로드 소스](https://wiki.openwrt.org/doc/howto/buildroot.exigence#downloading_sources) 참조) :
<pre> git clone https://github.com/openwrt/openwrt.git </pre>

이렇게하면 OpenWrt 빌드 시스템 빌드 디렉토리 인 'openwrt'디렉토리가 생성됩니다 <br>
OpenWrt 툴체인 "OpenWrt 빌드 시스템"이 포함되어 있습니다. <br>
HTTPS를 사용하여 압축된 소스를 다운로드하십시오.<br>
파일 이름 : openwrt-master.zip<br>
현재 체크섬 <br>
md5 : e450f968e19abd733458a1b3b2fe59c8 <br>
sha256 : 4f268c75c5525c5a9a74766a2e473aa085ed7a1262fda72c0e9575b48414fdba <br>

1. (선택 사항) 사용 가능한 모든 "피드"를 다운로드하여 설치하십시오 (추가 옵션은 [Openwrt 피드](https://wiki.openwrt.org/doc/devel/feeds) 참조).
<pre> cd openwrt <br>
./scripts/feeds update -a <br>
./scripts/feeds install -a </pre>

2. OpenWrt 빌드 시스템에서 다음 명령 중 하나를 사용하여 빌드 시스템에서 누락 된 패키지를 확인하십시오.
<pre> make menuconfig (most likely you would like to use this) <br>
-OR- <br>
make defconfig <br>
-OR- <br>
make prereq <br>
// Note: If you use these in order, or use more than one, the **compilation will fail**.// </pre>
컴파일 할 내용을 선택해야합니다.

3. 빌드 진행 (즉, 다운로드 한 소스를 바이너리로 크로스 컴파일) \\ 크로스 컴파일 프로세스 후 트렁크 디렉토리에 총 크기가 3GiB 이상인 240000 개 이상의 파일이 포함되었습니다


***

## 알려진 전제 조건 및 해당 패키지 표
[표](https://wiki.openwrt.org/doc/howto/buildroot.exigence)

## Examples of Package Installations

### Ubuntu 12.04LTS:
<pre> sudo apt-get install build-essential subversion git-core libncurses5-dev zlib1g-dev gawk flex quilt libssl-dev xsltproc libxml-parser-perl mercur </pre>

## Downloading Sources

15.05 branch (Chaos Calmer)
Main repository
<pre> git clone -b chaos_calmer git://github.com/openwrt/chaos_calmer.git </pre>