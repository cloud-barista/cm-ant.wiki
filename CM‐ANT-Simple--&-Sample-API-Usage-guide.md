# 현황 및 변경 예정 사항
- ❗현재 api 에서는 load test, cost, price 등 성능 평가와 비용 추정과 관련된 기능의 api 가 적절하게 추상화 되어 있지 않습니다.
- ❗이와 관련해서 엔드포인트 변 및 사용성을 개선을 위한 api 명세 변경 등의 하기 목록과 같은 변경 사항이 v0.3.0 에 적용될 수 있습니다.

1) 성능 평가 및 비용 검증에 대한 엔드포인트 보완
2) 성능 평가 및 비용 검증 api 추가 및 변경(보완)
3) 성능 평가 및 비용 검증 api request param/body, response body 에 대한 변경(보완)

---
# Simple & Sample API Usage Guide

## 비용 추정 api 호출 흐름
1. 추천 모델 조회
2. [가격 추정 데이터 업데이트](#1-가격-추정-데이터-업데이트)
3. [가격 추정 데이터 조회](#2-가격-추정-데이터-조회)
4. 마이그레이션 프로세스
5. [비용 추정 데이터 업데이트](#3-비용-추정-데이터-업데이트)
6. [비용 추정 데이터 조회](#4-비용-추정-데이터-조회)

### 참고 사항
현재 마이그레이션 된 워크로드와 비용 추정 데이터간 연결 관계가 정의되어 있지 않습니다. <br>
비용 추정 흐름상 연결고리가 필요하기 때문에 워크로드와의 연결 고리를 정의하여 api 를 수정할 예정입니다.

---

## 비용 추정 api 명세

### 1. 가격 추정 데이터 업데이트
#### 설명
CSP, Region, InstanceType 에 대한 가격 데이터를 ant 로 불러와 저장합니다.


```json
{
  "providerName":"aws",
  "regionName": "eu-south-1",
  "instanceType":"t3a.large"
}
```

#### 요청 파라미터
- providerName: 요청 프로바이더명 (aws | azure | alibaba | tencent | gcp | ibm)
- regionName: CSP 와 매칭되는 region 명
- instanceType: CSP 와 매칭되는 instance type

모든 요청 파라미터는 cm-beetle 의 추천 모델에 대한 api 호출의 응답값으로 전달받습니다.

---

### 2. 가격 추정 데이터 조회

#### 설명
가격 추정 데이터를 업데이트하고 난 후 가격 추정 데이터를 조회합니다.
ant 의 데이터베이스에 저장된 가격 추정 데이터를 조회합니다.

요청으로 필터링 가능한 프로퍼티의 목록은 다음과 같습니다.
```text
query param: providerName, regionName, instanceType, vCpu, memory, osType
```

#### 쿼리 파라미터
- providerName: 요청 프로바이더명 (aws | azure | alibaba | tencent | gcp | ibm)
- regionName: CSP 와 매칭되는 region 명
- instanceType: CSP 와 매칭되는 instance type
- vCpu: number 형태로 원하는 사이즈의 cpu 하드 매칭
- memory: number 형태로 원하는 사이즈의 memory 하드 매칭
- osType: osType 하드 매칭


#### 응답 결과

```json

{
  "successMessage": "Successfully get price info.",
  "code": 200,
  "result":{
    "priceInfoList":[
      {
        "id": 1,
        "providerName": "aws",
        "regionName": "eu-south-1",
        "instanceType": "t3a.medium",
        "vCpu": "2",
        "memory": "4 GiB",
        "storage": "EBS only",
        "osType": "Linux",  // os type 이 다릅니다.
        "productDescription": "productFamily= Compute Instance, version= 20240925190622",
        "originalPricePolicy": "OnDemand",
        "pricePolicy": "OnDemand",
        "unit": "PerHour",
        "currency": "USD",
        "price": "0.0431000000",
        "calculatedMonthlyPrice": 31.032,
        "priceDescription": "$0.0431 per On Demand Linux t3a.medium Instance Hour",
        "lastUpdatedAt": "2024-10-02T01:57:45.320293Z"
      },
      {
        "id": 2,
        "providerName": "aws",
        "regionName": "eu-south-1",
        "instanceType": "t3a.medium",
        "vCpu": "2",
        "memory": "4 GiB",
        "storage": "EBS only",
        "osType": "Ubuntu Pro",  // os type 이 다릅니다.
        "productDescription": "productFamily= Compute Instance, version= 20240925190622",
        "originalPricePolicy": "OnDemand",
        "pricePolicy": "OnDemand",
        "unit": "PerHour",
        "currency": "USD",
        "price": "0.0466000000",
        "calculatedMonthlyPrice": 33.552,
        "priceDescription": "$0.0466 per On Demand Ubuntu Pro t3a.medium Instance Hour",
        "lastUpdatedAt": "2024-10-02T01:57:45.320293Z"
      },
      {"id": 3, "providerName": "aws", "regionName": "eu-south-1", "instanceType": "t3a.medium",…},
      {"id": 4, "providerName": "aws", "regionName": "eu-south-1", "instanceType": "t3a.medium",…},
      {"id": 5, "providerName": "aws", "regionName": "eu-south-1", "instanceType": "t3a.medium",…},
      {"id": 6, "providerName": "aws", "regionName": "eu-south-1", "instanceType": "t3a.medium",…},
      {"id": 7, "providerName": "aws", "regionName": "eu-south-1", "instanceType": "t3a.medium",…},
      {"id": 8, "providerName": "aws", "regionName": "eu-south-1", "instanceType": "t3a.medium",…}
    ],
    "resultCount": 8
  }
}

```
---

### 3. 비용 추정 데이터 업데이트

#### 설명
마이그레이션 된 워크로드에 대한 운영 비용 데이터를 ant 로 불러와 저장합니다.
저장 가능한 기간은 현재 부터 최대 14일간의 비용데이터만 저장 가능하며, 호출 1건당 Cost Explorer Api 사용 비용 0.01$ 가 연결된 aws 계정에 청구됩니다.

해당 api 는 현재 nsId, mciId 와 연관 관계가 없기 때문에 워크로드를 선택하거나 워크플로우를 선택하는 방식으로 작동하지 않습니다. (추후 변경 예정입니다.)

```json
{
  "migrationId": "1",  ## 현재 사용되지 않으나 추후 마이그레이션 id 를 통해 관련 리소스에 대한 정보를 조회할 수 있을 것으로 생각하고 넣어둔 값
  "connectionName": "aws-us-east-1",
  "costResources": [
    {
      "resourceType": "VM",
      "resourceIds": [
        "i-02dxxxxxxdec4"
      ]
    },
    {
      "resourceType": "VNet",
      "resourceIds": [
      	"eni-06cxxxxxx02e34"
      ]
    },
    {
      "resourceType": "DataDisk",
      "resourceIds": [
      	"vol-0917xxxxxxe2f6"
      ]
    }
  ],
  "awsAdditionalInfo": {  # eni 추가 시 자원 별 사용 가격 데이터 조회를 위한 id 조합을 위해 필요한 데이터
    "ownerId": "xxxxxxxxxxxx",  # 12 자리 숫자
    "regions": [
      "ap-northeast-2"
    ]
  }
}
```

#### 요청 파라미터
- migrationId (현재 사용하지 않습니다.): 현재 사용되지 않으나 추후 마이그레이션 id 를 통해 관련 리소스에 대한 정보를 조회할 수 있을 것으로 생각하고 넣어둔 값
- connectionId : 조회를 위해 사용되는 등록된 aws connection 이름 (변경 예정)
- costResources: 비용 정보를 조회하기 위해 필요한 내용
  - resourceType: 어떤 리소스의 비용 정보를 조회할 것인지 정의 (VM|VNet|DataDisk)
  - resourceIds: 해당 타입에 해당하는 리소스 id 리스트
- awsAdditionalInfo: aws 비용 조회에 추가적으로 필요한 데이터
  - ownerId: 12자리 숫자로 구성된 aws 값
  - regions: eni 조합시 필요한 region 이름 (VNet 비용 조회 용도)

---

### 4. 비용 추정 데이터 조회

#### 설명
사용자의 필터 조건에 맞는 비용 데이터를 ant 의 데이터베이스에서 조회합니다. 비용 추정 데이터 업데이트를 진행한 후 조회를 진행해야 합니다.
 ant 의 데이터베이스에서 조회하기 때문에 별도의 api 호출 비용이 발생하지 않습니다.


```text
Query Param: startDate(format 2024-09-10), endDate(format 2024-09-15), costAggregationType, providerName, resourceTypes, resourceIds, dateOrder, resourceTypeOrder
```

#### 요청 파라미터
- startDate: 2024-10-08 형식의 시작 날짜(포함)
- endDate: 2024-10-08 형식의 종료 날짜(포함)
- costAggregationType: 비용 데이터 조회 묶음 간격 (*daily|weekly|monthly)
- providerName: provider 로 필터링 하기 위한 값 (현재는 aws 만 제공)
- resourceType: 조회를 원하는 리소스 타입 (VM|VNet|DataDisk|Etc|)
- resourceIds: 조회 원하는 리소스 id 목록
- dateOrder: 날짜 기준 오름차순 내림차순 (asc|desc)
- resourceTypeOrder: resourceType 오름차순 내림차순 (asc|desc)


#### 응답 결과

```json
{
  "successMessage": "Successfully retrieved load test result",
  "code": 200,
  "result":[
    {
      "provider": "aws",
      "resourceType": "VM",
      "category": "EC2 - Other",
      "resourceId": "vol-091xxxxxxe2f6",
      "unit": "USD",
      "date": "2024-10-01T00:00:00Z",
      "totalCost": 0.0235354848
    },
    {
      "provider": "aws",
      "resourceType": "VM",
      "category": "Amazon Elastic Compute Cloud - Compute",
      "resourceId": "i-02d5xxxxxc4",
      "unit": "USD",
      "date": "2024-10-01T00:00:00Z",
      "totalCost": 0.6912
    },
  ]
}

```

---
---

## 성능 평가 api 호출 흐름
1. migration 된 워크로드 선택
    - nsId, mciId, vmId
2. [metrics agent 설치 요청](#1-메트릭-에이전트-설치-optional)
3. [성능 평가를 위한 시나리오 사용자 입력 후 성능 평가 수행](#3-성능-평가를-위한-부하-발생-시작)
4. [워크로드를 대상으로 수행한 성능 평가 상태 조회](#4-부하-발생-상태-확인)
    - 워크로드에 상태 표시가 가능하도록
5. [워크로드를 대상으로 수행한 성능 평가 결과 조회](#5-성능-평가-결과-확인)

### 참고 사항
현재 마이그레이션 된 워크로드와 성능 평가 실행 사이에 연결 관계가 프레임워크에 정의되어 있지 않습니다. <br>
성능 평가 흐름상 워크로드와 성능 평가는 링크가 필요해 보이며 지난번 말씀주셨던 것 처럼 연결 고리를 추가 예정입니다.

---

## 성능 평가 api 명세
### 1. 메트릭 에이전트 설치 optional
#### 설명
성능 평가시 추가적으로 메트릭을 수집하기 위해 사용할 메트릭 에이전트를 설치하는 단계. 메트릭 에이전트를 통해 부하 발생 시 인프라의 CPU, 메모리, 네트워크 I/O, 디스크 I/O 등의 지표 정보 수집 가능

별도로 설치하지 않고 성능 평가를 진행하는 경우 latency 와 request per second 등 http 요청에 대한 지표만 수집합니다.

```json
{
  "nsId": "nsId",
  "mcisId": "mcisId",
  "vmId": "vmId"  # optional 
}

```
#### 요청 프로퍼티
- nsId: 네임스페이스 ID
- mciId: MCI ID


-----


### 2. 성능 평가용 Load Generator 설치 optional
#### 설명
성능 평가 실행을 위해 부하를 발생하기 위한 Load Generator를 설치하는 단계입니다. 
Local 또는 Remote 환경에 설치할 수 있습니다.

별도로 설치하지 않고 성능 평가를 실행하는 경우 부하 발생 실행 요청의 프로퍼티인 `installLocation` 을 확인하여 부하 발생기 설치를 진행합니다.

```json
{
  "installLocation": "local"  // local | remote
}
```

#### 프로퍼티
- installLocation: 설치 위치 (local 또는 remote)
  - local: 현재 ANT가 작동하는 환경(Ubuntu 기반)에 설치
  - remote: Tumblebug의 recommendVM을 통해 VM을 프로비저닝한 후 프로비저닝 된 VM 에 설치


-----


### 3. 성능 평가를 위한 부하 발생 시작
#### 설명
성능 평가를 위한 부하 테스트를 실행하는 단계입니다.



```json
{
  "installLoadGenerator": {
    "installLocation": "remote"
  },
  "testName": "testv1",
  "virtualUsers": "10",
  "duration": "360",
  "rampUpTime": "10",
  "rampUpSteps": "2",
  "hostname": "sftptogo.com",
  "port": "443",
  "agentHostname":"",
  "agentInstalled": false,
  "httpReqs": [
    {
      "method": "get",
      "protocol": "https",
      "hostname": "",
      "port": "",
      "path": "",
      "bodyData": ""
    }
  ]
}
```

#### 프로퍼티
- installLoadGenerator: Load Generator 설치 위치 (앞서 설치한 경우 설치 스킵)
  - installLocation: 설치 위치 (remote 또는 local)
- testName: 테스트 이름
- virtualUsers: 가상 사용자 수
- duration: 테스트 실행 시간 (초 단위)
- rampUpTime: 부하 증가 시간 (초 단위)
- rampUpSteps: 부하 증가 단계 수
- hostname: 테스트 대상 호스트명
- port: 포트 번호
- agentHostname: 에이전트가 설치된 호스트명 (Optional)
- agentInstalled: 에이전트 설치 여부
- httpReqs: HTTP 요청 리스트
  - method: HTTP 메소드 (GET, POST)
  - protocol: 통신 프로토콜 (http, https)
  - hostname: 요청할 호스트명
  - port: 포트 번호
  - path: 요청 경로
  - bodyData: 요청 본문 데이터 (Optional)


-----



### 4. 부하 발생 상태 확인
#### 설명
부하 발생 상태를 확인합니다. 부하 발생이 진행되고 있는 상태와 정보를 반환합니다.

```text
Path Param
loadTestKey: 성능 평가 실행 시 반환된 테스트 키
```



------


### 5. 성능 평가 결과 확인

#### 설명
부하 발생이 완료된 후, 성능 평가 결과를 조회하는 단계입니다.

```text
Query Param

loadTestKey: 성능 평가 실행 시 반환된 테스트 키
format: 결과 형식 (normal 또는 aggregate)
```

만약 모니터링 에이전트가 설치된 경우, 메트릭 에이전트를 통해 수집된 cpu, memory, disk, network 등과 같이 수집된 지표를 조회합니다.

```text
Query Param:
loadTestKey: 성능 평가 실행 시 반환된 테스트 키
```



#### 성능 평가 응답
aggregate 의 경우 결과에 대한 집계된 값입니다.
normal 은 시계열 데이터 표현이 가능한 응답 형태입니다. (현재 모든 요청에 대한 결과값을 보내기 때문에 결과가 상당히 커서 gzip 압축으로 보내는데 결과 샘플링이 추후 필요할 듯 합니다.)

```json
 "[aggregate]": {
    "code": 0,
    "errorMessage": "string",
    "result": [
      {
        "average": 0,  # 평균 latency (ms)
        "errorPercent": 0,  # error 비율
        "label": "string", # 테스트 이름
        "maxTime": 0,  # 최대 latency  (ms)
        "median": 0,  # 중간 값 latency (ms)
        "minTime": 0,   # 최소 latency (ms)
        "ninetyFive": 0,  # latency 95% 값 (ms)
        "ninetyNine": 0,  # latency 99% 값 (ms)
        "ninetyPercent": 0,  # latencyt 90% 값 (ms)
        "receivedKB": 0,  # 받은 KB / sec
        "requestCount": 0,  # 발생한 총 요청 count
        "sentKB": 0,  # 보낸 KB / sec
        "throughput": 0  # 요청에 대한 처리량 / sec
      }
    ],
    "successMessage": "string"
  },
  "[normal]": {
    "code": 0,
    "errorMessage": "string",
    "result": [
      {
        "label": "string",
        "results": [  # 단일 요청에 대한 단일 결과 값들의 목록
          {
            "bytes": 0,
            "connection": 0,
            "elapsed": 0,  # 개별 요청 총 소요 시간 (ms)
            "idleTime": 0,
            "isError": true,  # 에러 여부
            "latency": 0,  # 개별 요청 지연 시간 (ms)
            "no": 0,
            "sentBytes": 0,
            "timestamp": "string",  # 개별 요청 발생 시간
            "url": "string"
          }
        ]
      }
    ],
    "successMessage": "string"
  }
}
```
#### 성능 평가 결과 응답

```json
{
  "code": 0,
  "errorMessage": "string",
  "result": [
    {
      "label": "string",  # 아래 수집 지표에 대한 목록에서 확인 가능
      "metrics": [  
        {
          "isError": true,  # 해당 요청에 대한 에러 여부
          "timestamp": "string",  # 개별 요청 발생 시간
          "unit": "string",  # 아래 수집 지표에 대한 목록에서 확인 가능
          "value": "string"  # 수집 지표에 대한 값
        }
      ]
    }
  ],
  "successMessage": "string"
}
```


##### 수집 지표에 대한 목록
```json
"cpu_all_combined": {  # 전체 cpu 사용률
		Unit:     "%",
	},
	"cpu_all_idle": {  # 유휴 cpu 비율
		Unit:     "%",
	},
	"memory_all_used": {  # 메모리 사용률
		Unit:     "%",
	},
	"memory_all_free": {  # 유휴 메모리 비율
		Unit:     "%",
	},
	"memory_all_used_kb": {  # 메모리 사용 kb
		Unit:     "mb",
	},
	"memory_all_free_kb": {  # 유휴 메모리 kb
		Unit:     "mb",
	},
	"disk_read_kb": {  # 디스크 읽기 kb
		Unit:     "kb",
	},
	"disk_write_kb": {   # 디스크 쓰기 kb
		Unit:     "kb",
	},
	"disk_use": {  # 디스크 사용율
		Unit:     "%",
	},
	"disk_total": {  # 총 디스크 용량 mb
		Unit:     "mb",
	},
	"network_recv_kb": {  # 네트워크 수신 kb
		Unit:     "kb",
	},
	"network_sent_kb": {  # 네트워크 발신 kb
		Unit:     "kb",
	},
```




