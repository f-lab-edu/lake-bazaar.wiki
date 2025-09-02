# GCP · OCI 무료 인스턴스 구성 

---

### (1) GCP 5노드 (Spot + $300 크레딧)
- **사이징(안 A)**: `e2-standard-2 (2 vCPU / 8GB)` × **5대**  
- **사이징(안 B)**: `e2-standard-2` × **3대** + `e2-small (2 vCPU / 2GB)` × **2대**  
- **요금 전략**: **Spot(Preemptible)** 로 **~60–91% 할인**, 첫 가입 **$300 크레딧**으로 **사실상 0원 체험** 범위 내 운용.
- **HDFS 복제계수**: **3** (노드 5대 구성 가정)  
- **장점**: x86 생태계 패키지 풍부, 리소스 여유(5노드), 장애 내성/실습 시나리오 다양.  
- **주의**: Spot 선점 종료 대비(Decommission/Graceful shutdown), 존 분산 권장.

---

### (2) OCI 4노드 (Always Free 한정 설계)
- **사이징**: `Ampere A1 (Arm64) 1 OCPU / 6GB RAM` × **4대**  
- **총합**: **4 OCPU / 24GB RAM**  
- **HDFS 복제계수**: **2** (용량·Always Free 범위 고려), **ZK 3-Quorum 유지**, **NN-HA + ZKFC** 정상 운용.  
- **요금 전략**: **완전 무료(Always Free 한도 내)**  
- **장점**: 비용 완전 제로, HA 토폴로지 실습 가능.  
- **주의**: **Arm64** 바이너리/네이티브 라이브러리(예: `hadoop-snappy`) 확인 필요. 자바 기반은 대체로 문제 없음.

---

## 예상 클러스터 구성도

### GCP 5노드 (복제계수=3)
| 노드 | 인스턴스 |
|---|---|
| `gcp-nn1` | e2-standard-2 |
| `gcp-nn2` | e2-standard-2 |
| `gcp-dn1` | e2-standard-2 |
| `gcp-dn2` | e2-standard-2 (또는 e2-small) |
| `gcp-dn3` | e2-standard-2 (또는 e2-small) |

> 메타스토어: 학습·비용 절감을 위해 **로컬 MySQL** (nn2 또는 dn2)에 구성 → 이후 **Cloud SQL**로 이관 실습(옵션).  
> 스토리지: **pd-balanced** 권장, DataNode는 추가 데이터 디스크 마운트.

---

### OCI 4노드 (복제계수=2)
| 노드 | 인스턴스
|---|---|
| `oci-nn1` | A1 1OCPU/6GB
| `oci-nn2` | A1 1OCPU/6GB
| `oci-dn1` | A1 1OCPU/6GB
| `oci-dn2` | A1 1OCPU/6GB

> Arm64 유의: JDK 11/17 arm64, Hadoop/Spark는 자바 기반이라 주로 OK. **네이티브 코덱(snappy)** 등은 **arm64 빌드** 또는 **자바 구현 대체** 확인.

---
