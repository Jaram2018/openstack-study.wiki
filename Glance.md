# About Glance
## 1. Glance 란 ?
- OpenStack 에서 운영체제 이미지를 관리
- 다양한 Hypervisor 에서 사용할 수 있는 VM 이미지를 관리하고, VM 에 설치된 OS 를 보관 및 관리

## 2. Virtual Machine Image Type
- Hypervisor 종류에 따라 서로 다른 VM 이미지 지원
### Image Format 의 종류와 설명
> [raw] 구조화 되지 않은 디스크 포맷  
> [qcow2] QEMU 애뮬레이터에 의해 지원되는 포맷 / 동력 확장이 가능 / Copy or Write 가능  
***
> [vhd] VMware, VirtualBox 와 같은 Virtual Machine 모니터에 의해 사용되는 일반적인 디스크 포맷  
> [vmdk] 일반적인 디스크 포맷으로, 여러 VM 모니터에 의해 지원  
> [vdi] VirtualBox 모니터와 QEMU 애뮬레이터에 의해 지원되는 디스크 포맷  
> [iso] 광학디스크나 CD, ROM 의 데이터 콘텐트를 지원하는 아카이브 포맷  
***
> [aki] Amazon 커널 이미지  
> [ari] Amazon 램 디스크 이미지  
> [ami] Amazon 머신 이미지  

## 3. Cloud OS Image
- 리눅스의 대부분의 운영체제는 오픈스택이나 아마존 AWS 에서 바로 사용 가능한 이미지를 제공
- 운영체제를 설치한 이미지를 Glance 에 등록
- Glance 에 등록된 이미지를 이용해 Nova Hipervisor 가 인스턴스 생성  
(클라우드는 VirtualBox 나 VMware 에서 생성하는 가상머신처럼 이미지를 내려받아 설치 하는 것이 아님 -> 즉, 가상화)
### 지원하는 Image
> Cirros, Ubuntu, Fedora, OpenSuSe 12.3, Window Server 2012, RedHat, 기타 ...

