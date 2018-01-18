OpenWrt에서 "Feed"는 공통 위치를 공유하는 패키지([packages](https://wiki.openwrt.org/doc/devel/packages)) 모음입니다. 피드는 원격 서버, 버전 제어 시스템, 로컬 파일 시스템 또는 지원되는 피드 메소드가 있는 프로토콜을 통한 단일 이름 (경로 / URL)으로 주소 지정이 가능한 다른 위치에 상주 할 수 있습니다.

Feeds는 OpenWrt Buildroot에 대한 미리 정의된 패키지 빌드 레시피입니다.

## Working with Feeds

### 피드 구성
사용 가능한 피드 목록은 feeds.conf 파일 (또는 feeds.conf가없는 경우 feeds.conf.default)에서 구성됩니다. 이 파일에는 피드 목록, 행 당 하나, 빈 줄 수 등이 들어 있습니다. 주석은 #로 시작하고 줄 끝으로 확장되며 구문 분석 중에 무시됩니다. 각 피드 행은 3 개의 공백으로 구분 된 구성 요소로 구성됩니다 : 피드 메소드, 피드 이름 및 피드 소스.


r41875부터 <buildroot dir> /feeds.conf.default 파일에는 다음이 포함됩니다.
<pre>src-git packages https://github.com/openwrt/packages.git
src-git luci http://git.openwrt.org/project/luci.git
src-git routing https://github.com/openwrt-routing/packages.git
src-git telephony http://git.openwrt.org/feed/telephony.git
src-git management https://github.com/openwrt-management/packages.git
#src-git oldpackages http://git.openwrt.org/packages.git
#src-svn xwrt http://x-wrt.googlecode.com/svn/trunk/package
#src-svn phone svn://svn.openwrt.org/openwrt/feeds/phone
#src-svn efl svn://svn.openwrt.org/openwrt/feeds/efl
#src-svn xorg svn://svn.openwrt.org/openwrt/feeds/xorg
#src-svn desktop svn://svn.openwrt.org/openwrt/feeds/desktop
#src-svn xfce svn://svn.openwrt.org/openwrt/feeds/xfce
#src-svn lxde svn://svn.openwrt.org/openwrt/feeds/lxde
#src-link custom /usr/src/openwrt/custom-feed</pre>

<pre>
src-git packages https://github.com/reponame/packages.git;special_branch
src-git packages https://github.com/reponame/packages.git^commithash </pre>

이 글을 쓰는 시점에서 다음과 같은 방법이 지원됩니다.
<pre>src-bzr : bzr을 사용하여 소스 경로 / URL에서 데이터를 다운로드합니다.
src-cpy : 데이터가 소스 경로에서 복사됩니다.
src-darcs : 데이터는 소스 경로 / URL에서 darcs를 사용하여 다운로드됩니다.
src-git : 데이터는 git을 사용하여 소스 경로 / URL에서 다운로드됩니다. 1) 2)
src-gitsvn : Subversion 저장소와 git 간의 양방향 작업
src-hg : 데이터는 소스 경로 / URL에서 hg를 사용하여 다운로드됩니다.
src-link : 원본 경로에 대한 심볼릭 링크가 생성됩니다.
src-svn	: 데이터는 svn을 사용하여 소스 경로 / URL에서 다운로드됩니다.</pre>


피드 이름은 피드를 식별하고 피드에 대한 정보를 보유하기 위해 만들어진 여러 파일 및 디렉토리 이름의 기초로 사용됩니다. 피드 소스는 피드 데이터가 다운로드 되는 위치입니다.

"제한된 히스토리"옵션을 지원하는 버전 제어 시스템 (예 : -depth, bzr -lightweight)을 사용하는 위에 나열된 방법의 경우 사용 가능한 가장 작은 기록이 다운로드됩니다. 이는 좋은 기본 설정이지만 피드에 적극적으로 커밋하거나 커밋 기록을 사용하는 개발자는이 동작을 변경하려고 할 수 있습니다. 이것은 스크립트 / 피드를 적절하게 편집하거나 스크립트 / 피드를 사용하지 않고 피드를 체크 아웃하여 수행 할 수 있습니다.

### 피드 명령
피드는 스크립트 / 피드 스크립트를 통해 활용할 수 있습니다. 사용 가능한 명령 목록은 인수없이 scripts / feed를 호출하여 생성됩니다. 대부분의 명령에는 피드 정보가 로컬에서 사용 가능해야 하므로 업데이트를 먼저 실행해야합니다. 다음의 설명에서 "적용 가능한 패키지"라는 용어는 보통 -a 옵션을 사용할 때 피드의 명령줄 또는 모든 패키지에 주어진 패키지 이름을 나타냅니다.

### Clean
clean 명령은 피드의 모든 패키지에 대한 피드 색인 및 데이터를 포함하여 로컬에 저장된 피드 데이터를 제거합니다 (그러나 install 명령으로 작성된 심볼릭 링크는 아니며 update 명령으로 피드를 다시 다운로드 할 때까지 매달리게됩니다). 이는 피드 디렉토리와 모든 서브 디렉토리를 제거하여 수행됩니다.

### Install
install 명령은 적용 가능한 패키지 및 해당 패키지가 종속 된 패키지 (직접 종속성 및 빌드 종속성 모두)를 설치합니다. 설치 프로세스는 packages / feeds / $ feed_name / $ package_name에서 feeds / $ feed_name / $ package_name으로 기호 링크를 작성하여 패키지의 디렉토리 계층 구조를 검색 할 때 패키지가 구성 프로세스에 포함되도록합니다.

<pre>
./scripts/feeds install -a : 모든 패키지를 설치하십시오 (권장하지 않음, 필요한 패키지 만 설치하십시오).
./scripts/feeds install luci : LuCI 패키지 만 설치하십시오.
./scripts/feeds install -a -p luci : 기본 피드 (-p)에서 모든 (-a) 패키지를 설치하여 전체 LuCI WebUI를 설치합니다. </pre>
<br>
기본적으로 사용할 수있는 피드 목록은 위 섹션을 참조하십시오.

### List
list 명령은 적용 가능한 피드의 색인 파일에서 각 피드의 패키지 목록을 읽고 표시합니다. 색인 파일은 피드 디렉토리에 .index 접미어가 붙은 피드 이름과 함께 저장됩니다. 이 파일은 update 명령에 의해 생성됩니다.

### Search
search 명령은 피드 메타 데이터를 읽고 지정된 검색 기준과 일치하는 패키지를 나열합니다.

### Uninstall
uninstall 명령은 install 명령의 반대입니다 (종속 패키지를 어떤 식으로든 다루지는 않지만). 패키지 / 피드의 하위 디렉토리에서 패키지에 대한 모든 심볼릭 링크를 제거합니다.

### Update
스크립트 / 피드 업데이트가 호출되면 적용 가능한 각 피드가 소스 위치에서 피드 이름이있는 피드의 하위 디렉토리로 다운로드됩니다. 그런 다음 피드의 패키지 정보를 목록 및 검색 명령에 사용되는 색인 파일로 구문 분석합니다.
<pre>./scripts/feeds update packages luci : 패키지와 루시 피드를 체크 아웃하십시오. </pre>


또한 update는 feeds / $ feed_name.tmp / location에 설정된 피드 위치를 저장하여 설정 변경을 감지하고 적절히 처리할 수 ​​있습니다. <br><br>

검색 후 다운로드 한 패키지를 "설치"해야합니다. 설치 후에만 ​​구성 인터페이스에서 사용할 수 있습니다

### Custom Feeds
이제 패키지를 개발했고, 이제는 make menuconfig를 통해 패키지를 사용하려고합니다. 패키지를 개발 중이며 OpenWrt에 패키지를 포함시키기 전에 빌드에서 테스트 하려고 합니다.
<br><br>
솔루션은 사용자 지정 피드입니다. 완전히 새로운 피드를 만들거나 표준 피드 중 하나의 수정된 버전을 사용할 수 있습니다.


### 패키지 디렉토리 만들기
### 기존 피드에 패키지 추가하기

이 예에서는 사용자가 기본 디렉토리로 / home / user / openwrt에 있다고 가정합니다.

1. 현재 프로젝트 디렉토리 프로젝트를 만듭니다.
2. 그런 다음 / home / user / openwrt / project에있는 동안
- svn co svn : svn.openwrt.org/openwrt/trunk openwrt (OpenWRT 기본 시스템 용)
    - svn co svn : svn.openwrt.org/openwrt/packages 패키지 (패키지 피드 용)
3. / home / user / openwrt / project / packages 아래의 적절한 하위 디렉토리에 패키지를 추가하십시오.

### 나만의 피드 만들기
1. 위와 같이 프로젝트 디렉토리를 만들고 트렁크를 만듭니다.
2. 패키지가 이 예에서 / home / user / openwrt / project / customfeed / packagedir 아래에 있도록 패키지 디렉토리를 만들고 패키지를 패키지에 복사합니다 (예 : cppackagedir / home / user / openwrt / project / customfeed /)

### Using Feed
1. feeds.conf (즉, /home/user/openwrt/project/openwrt/feeds.conf)를 수정하십시오.
2. 피드에 액세스 할 새 줄을 추가합니다 (패키지 피드에 추가하면 일반 패키지 피드를 주석 처리합니다).
3. 예 : 
<pre>#srv-svn packages svn://svn.openwrt.org/openwrt/packages
src-link customfeed /home/user/openwrt/project/packages</pre>
<br>
또는 두 번째 예제의 경우 :
<pre>src-link customfeed /home/user/openwrt/project/customfeed</pre>

1. 피드 업데이트 : <buildroot 디렉토리> (예 : / home / user / openwrt / project / openwrt)에서 수행 할 작업 :
<pre>./scripts/feeds update customfeed</pre>

2. 그런 다음 설치하십시오.
<pre>./scripts/feeds install -p customfeed</pre>

3. 이제 패키지를 사용할 수 있어야합니다.
<pre>make menuconfig</pre>

### 설명
다운로드 한 소스 (Makefile 패키지에서 참조)는 없습니다 ... 다운로드는 먼저 gzip 된 .gz 파일로 <buildroot> / dl로갑니다. 그리고 거기에 저장되고 / build_dir에 압축이 풀립니다. 예 : <buildroot> / build_dir / target - * / 아래에 각 패키지의 소스에 대한 하위 디렉토리가 있습니다.