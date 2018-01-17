## Working with patches
OpenWrt Buildroot는 간편한 패치 관리를 위해 [퀼트](https://en.wikipedia.org/wiki/Quilt%20(software))(Quilt)를 통합합니다. 이 문서에서는 새 패치 추가 또는 기존 패치 편집과 같은 일반적인 패치 작업에 대해 설명합니다.

### Prepare quilt configuration
Quilt가 OpenWrts 선호 형식으로 패치를 작성하게하려면 공통 diff 및 패치 옵션을 포함하는 구성 파일 .quiltrc를 로컬 홈 디렉토리에 작성해야합니다.

<pre>cat > ~/.quiltrc
QUILT_DIFF_ARGS="--no-timestamps --no-index -p ab --color=auto"
QUILT_REFRESH_ARGS="--no-timestamps --no-index -p ab"
QUILT_SERIES_ARGS="--color=auto"
QUILT_PATCH_OPTS="--unified"
QUILT_DIFF_OPTS="-p"
EDITOR="nano"
</pre>

## Adding a new patch
기존 패키지 예제에 완전히 새로운 패치를 추가하려면 소스 디렉토리를 준비하십시오.
<pre> make package/example/{clean,prepare} V=s QUILT=1 </pre> 

호스트 측 패키지의 경우 make 대상을 자세히 설명 할 수 있습니다.
<pre>make package/example/host/{clean,prepare} V=s QUILT=1</pre> 

이렇게하면 소스 타볼의 압축을 풀고 기존 패치를 퀼트 패치 시리즈 (있는 경우)로 준비합니다. 자세한 출력에는 소스가 추출 된 위치가 표시됩니다.

준비된 소스 디렉토리로 변경하십시오.

<pre>cd build_dir/target-*/example-*</pre>

참고 : build_dir / target - * / BUILD_VARIANT / example- *에서 소스를 추출 할 때 레벨을 한 단계 낮추어야 할 수도 있습니다. 이것은 패키지의 여러 빌드 변형이 Makefile에 정의 된 경우 발생합니다.

quilt push을 사용하여 기존의 모든 패치를 적용하십시오.
<pre>quilt push -a</pre>

quilt 새 명령을 사용하여 새 빈 패치 파일을 만듭니다.
<pre>quilt new 010-main_code_fix.patch</pre>
* 이름은 숫자로 시작해야하며 그 뒤에 하이픈과 변경된 내용에 대한 간단한 설명이 있어야합니다
* 선택한 수는 기존 패치보다 높아야합니다. 패치 목록을 보려면 퀼트 계열을 사용하십시오.
* 패치 파일 이름은 짧아야하지만 설명이 있어야합니다.

빈 패치를 작성한 후에는 편집 할 파일을 파일과 연관시켜야합니다. 퀼트 추가 명령을 사용할 수 있습니다 - 일단 파일이 추가되면 평소와 같이 편집 할 수 있습니다.<br>
파일을 추가하고 편집기에서 열어 본 바로 가기는 quilt edit 명령입니다.
<pre>quilt edit src/main.c</pre>
* src / main.c가 010-main_code_fix.patch에 추가됩니다.
* 이 파일은 .quiltrc의 EDITOR로 지정된 편집기에서 열립니다.

편집 할 필요가 있는 모든 파일에 대해 이것을 반복하십시오.
<br><br>
변경이 끝나면 quilt diff 명령으로 검토 할 수 있습니다.
<pre>quilt diff</pre>

diff가 괜찮은 것 같으면, 퀼트 새로 고침을 진행하여 변경된 내용으로 010-main_code_fix.patch 파일을 업데이트하십시오.
<pre>quilt refresh</pre>

buildroot의 최상위 디렉토리로 다시 변경하십시오.
<pre>cd ../../../</pre>

새 패치 파일을 buildroot로 이동하려면 패키지에서 update를 실행하십시오.
<pre>make package/example/update V=s</pre>

마지막으로 패키지를 다시 빌드하여 변경 사항을 테스트하십시오.
<pre>make package/example/{clean,compile} package/index V=s</pre>


문제가 발생하면 문제를 해결하기 위해 패치를 다시 편집해야합니다. 기존 패치를 편집하는 방법은 아래 섹션을 참조하십시오.

## Edit an existing patch
소스 디렉토리를 준비하는 것으로 시작하십시오.
<pre>make package/example/{clean,prepare} V=s QUILT=1</pre>


준비된 소스 디렉토리로 변경하십시오.
<pre>cd build_dir/target-*/example-*</pre>

사용 가능한 패치 목록을 나열하십시오.
<pre>quilt series</pre>


편집해야 할 패치로 이동 :
<pre>quilt push 010-main_code_fix.patch</pre>

* 유효한 패치 파일 이름을 전달할 때, 퀼트는 지정된 패치에 도달 할 때까지만 계열을 적용합니다
* 확실하지 않은 경우 퀼트 계열을 사용하여 기존 패치를 확인하고 상단을 퀼트하여 현재 위치를 확인하십시오
* 현재 위치가 원하는 패치와 일치하면 퀼트 팝을 사용하여 반대 순서로 패치를 제거하십시오
* "강제 실행"푸시 옵션 (예 : quilt push -f 010-main_code_fix.patch)을 사용하여 깨진 (즉, 거부 된) 패치를 대화식으로 적용 할 수 있습니다


quilt edit 명령을 사용하여 패치 된 파일을 편집하고 변경이 필요한 모든 파일에 대해 반복합니다.
<pre>quilt edit src/main.c</pre>

패치에 포함될 파일을 확인하십시오
<pre>quilt files</pre>

quilt diff로 변경 사항을 검토하십시오.
<pre>quilt diff</pre>

diff가 괜찮은 것처럼 보이면 퀼트 새로 고침을 진행하여 변경된 내용으로 현재 패치를 업데이트하십시오.
<pre>quilt refresh</pre>

buildroot의 최상위 디렉토리로 다시 변경하십시오.
<pre>cd ../../../</pre>

업데이트 된 패치 파일을 buildroot로 이동하려면 패키지에서 update를 실행하십시오.
<pre>make package/example/update V = s</pre>

마지막으로 패키지를 다시 빌드하여 변경 사항을 테스트하십시오.
<pre>package/example/{clean,compile} package/index V=s</pre>

## 커널 패치 추가 또는 편집

커널 패치 수정 프로세스는 패키지의 경우와 동일하며 make 대상과 디렉토리 만 다릅니다.
<br>커널의 경우 패치 용 하위 디렉토리가 추가로 사용되며 일반 / 모든 아키텍처에 공통적 인 패치가 포함되어 있으며 플랫폼 / 현재 대상에 관련된 패치가 포함되어 있습니다.

커널 트리를 준비하려면 다음을 사용하십시오.
<pre>make target/linux/{clean,prepare} V=s QUILT=1</pre>

자세 조정을 위해 소스 트리는 linux-architecture 하위 디렉토리에 있습니다.
<pre>cd build_dir/linux-*/linux-3.*</pre>

Barrier Breaker (트렁크)의 경우, 소스 트리는 target-architecture 서브 디렉토리에 있습니다 (잠재적으로 서브 테이블이 있음).
<pre>cd build_dir/target-*/linux-*/linux-3.*</pre>

변경 사항을 빌드 트리에서 buildroot 트리로 다시 이동하면 다음 작업이 수행됩니다 (이 작업을 수행하려면 트렁크로 돌아 가야합니다).
<pre>make target/linux/update package/index V=s <br>
(:! : 올바른 접두사인 platform/000-abc.patch 또는 generic/000-abc.patch로 패치 이름을 지정해야합니다. 그렇지 않으면 업데이트가 올바르게 작동하지 않을 수 있습니다.)</pre>

그 후, 우리의 패치가 적용되었는지 아닌지를 확인하고자한다면, 우리는 최상위 디렉토리로 갈 수 있습니다.
<pre>cd ../../../../</pre>

그리고 수정을위한 리눅스 폴더를 다시 준비하기
<pre>make target/linux/{clean,prepare} V=s QUILT=1</pre>

이 과정에서 적용된 모든 패치가 표시 될 것입니다. 우리가 패치를 배치한 디렉토리에 따라 generic / or platform /으로 시작됩니다. 적용된 패치를 검색하는 또 다른 방법은
<pre>quilt series</pre>

이전 섹션에서 설명한대로  _make target/linux/{clean,prepare}_을 만든 후에


## 툴체인(Tool Chain) 패치 추가 또는 편집
예 : gcc :

tool tree를 준비하려면 다음을 사용하십시오.
<pre>make toolchain/gcc/{clean,prepare} V=99 QUILT=1</pre>

소스 트리는 선택한 lib 및 gcc에 따라 다릅니다.
<pre>cd build_dir/toolchain-mips_r2_gcc-4.3.3+cs_uClibc-0.9.30.1/gcc-4.3.3</pre>

패치를 새로 고치려면 다음을 수행하십시오
<pre>make toolchain/gcc/update V=99</pre>

## 패치 새로 고침
패치된 패키지 (또는 커널)가 최신 버전으로 업데이트 되면 기존 패치가 더 이상 적용되지 않을 수 있으며 패치를 적용 할 때 패치가 제대로 표시되지 않을 수 있습니다. 전체 패치 시리즈를 rebase하기 위해서는 _refresh_ make target을 사용할 수 있습니다 :
<pre>make package/example/refresh V=s</pre>

커널의 경우 다음을 사용하십시오.
<pre>make target/linux/refresh V=s</pre>
