1、Nexus下载：https://help.sonatype.com/en/download.html

2、Nexus配置：nexus-3.90.1-01-win-x86_64/sonatype-work/nexus3/etc/nexus.properties

3、Maven仓库：自带一个maven-releases

4、conan2仓库：需要创建：https://help.sonatype.com/en/conan-repositories.html（1、conan-proxy仓库；2、conan-pr hosted仓库）

5、conan2的hosted仓库需要Enable the Conan Bearer Token Realm（1、Navigate to Settings → Security → Realms；2、Add the Conan Bearer Token Realm）