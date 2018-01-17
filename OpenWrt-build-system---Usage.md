## Prerequisites
설치 가능한 OpenWrt 펌웨어 이미지 파일을 생성한다. 8MB 

1. OpenWrt 빌드 시스템과 그 전제 조건을 OS에 설치하십시오.
2. ca. 3-4GB의 사용 가능한 하드 디스크 공간
3. 환경 변수:
* SED는 설정하면 안됩니다. 그렇다면, 컴파일하기 전에`unset SED`를 실행하십시오. (티켓 10612 참조)
* GREP_OPTIONS에는 초기 탭 또는 출력에 영향을주는 다른 옵션을 사용할 수 없습니다.
* ~/.bashrc의 PATH 변수 앞에 / staging_dir / host / bin 및 <buildroot dir> / staging_dir / toolchain- <platform> - <gcc_ver> - <libc_ver> / bin을 추가하십시오. 스테이징 디렉토리는 빌드 시작 직후에 생성되며 툴체인 빌드가 시작되면 툴체인 디렉토리가 생성됩니다. 빌드는 여러 셸을 생성합니다. 이 중 일부는 도구 체인 바이너리가 PATH에 존재할 것으로 예상합니다.

## Procedure
<pre> 1. 루트가 아닌 사용자에서 실행하세요
2. <buildroot dir> 디렉토리에있는 모든 명령을 실행하십시오. ~ / openwrt / trunk / </pre>

1. OpenWrt 소스를 업데이트하십시오.
2. 패키지 피드를 업데이트하고 설치하십시오.
3. 구하고자 하는 펌웨어 이미지를 구성하십시오.
4. 빌드를 시작하십시오. 이렇게하면 툴체인을 자동으로 컴파일하고, 소스를 Cross-compile하고, 패키지를 패키지화하고, 마지막으로 플래시 할 준비가 된 이미지를 생성합니다.
5. OpenWrt 설치로 진행하십시오

### Checking out source
If you want to use trunk, use the below line.
<pre> git clone https://www.github.com/openwrt/openwrt </pre>

If you want to use a release source, use this:
<pre> git clone https://www.github.com/openwrt/openwrt -b chaos_calmer </pre>