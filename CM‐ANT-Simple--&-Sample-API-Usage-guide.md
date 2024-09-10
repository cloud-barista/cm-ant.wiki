# 현황 및 변경 예정 사항
- 현재 api 에서는 load test, cost, price 등 성능 평가와 비용 추정과 관련된 기능의 api 가 적절하게 추상화 되어 있지 않습니다.
- 이와 관련해서 적절한 인터페이스 변경 및 사용자 사용성을 개선을 위한 api 명세 변경 등의 변경 사항이 v0.3.0 에 적용될 수 있습니다.
- 주요한 사항은 다음과 같습니다.

1) 성능 평가 및 비용 검증에 대한 엔드포인트 보완
2) 성능 평가 및 비용 검증 api 추가 및 변경(보완) - 현재 존재하는 api 에 대한 삭제는 없을 예정
3) 성능 평가 및 비용 검증 api request param/body, response body 에 대한 변경(보완)

---
# Simple & Sample API Usage Guide
## Performance Evaluation
### 1) 모니터링 에이전트 설치 api (optional)
- 성능 평가가 진행되는 과정에서 cpu, memory, network i/o, disk i/o 와 관련된 지표 수집을 위해선 monitoring agent 설치가 필요하다.
- Endpoint: **POST /ant/api/v1/load/monitoring/agent/install**
- request body: 
```json
{
  "nsId": "coffeeshop",
  "mcisId": "starbucks"
}
```

### 2) 성능 평가용 load generator 설치 (optional)
- 성능 평가 실행을 위해 load generator 설치를 수동으로 진행할 수 있다.
- Endpoint: **POST /ant/api/v1/load/generators**
- request body:
```json
{
  "installLocation": "local" # local | remote
}
```
- local 의 경우 ant 가 작동하고 있는 환경(ubuntu 기반 환경) 설치한다.
- remote 의 경우 tumblebug 의 recommendVM 을 통해 vm 을 프로비저닝 한 후 해당 vm 환경에 설치한다.

### 3) 성능 평가 실행
- 성능 평가 실행 (내부적으로 성능 평가용 부하 발생기 설치를 진행한다) 을 위해 사용자의 요청을 적절하게 추가해서 성능 평가를 실행할 수 있다.
- Endpoint: **POST /ant/api/v1/load/tests/run**
- RequestBody: 
```json
{
  "installLoadGenerator": {
    "installLocation": "remote"
  },
  "testName": "testv1",
  "virtualUsers": "10",
  "duration": "360",  # second - 현재는 긴 시간 테스트를 진행하는 것을 고려해두지 않았습니다.
  "rampUpTime": "10",
  "rampUpSteps": "2",
  "hostname": "sftptogo.com",
  "port": "443",
  "agentHostname":"",
  "agentInstalled": false,  # host 의 agent 설치 여부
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
### 4) 성능 평가 수동 멈춤
- 사용자가 실행한 성능 평가를 종료한다.
- Endpoint: **POST /ant/api/v1/load/tests/run**
- RequestBody: 
```json
{
  "loadTestKey": "string"
}

```

### 5) 성능 평가 결과 확인
- 성능 평가 결과 확인을 하는 api 를 호출해서 성능 평가의 결과가 어떻게 나왔는지 조회한다.
- Endpoint: **GET /ant/api/v1/load/tests/result?loadTestKey={loadTestKey}&format={format}**
- Query Param: loadTestKey, format(normal|aggregate)


### 6) 성능 평가 metric 조회 (optional)
- 성능 평가 시 agent 가 설치되어 있는 경우 성능 평가에 대한 지표를 조회한다.
- Endpoint: **GET /api/v1/load/tests/result/metrics?loadTestKey={loadTestKey}**
- Query Param: loadTestKey


---


## Price Estimation
### 1) 가격 추정 데이터 업데이트
- 특정한 인스턴스 타입에 대한 가격 데이터를 ant 로 불러와 저장한다.
- Endpoint: **POST /ant/api/v1/price/info**
- request body: 
```json
{
  "providerName":"aws",
  "regionName": "eu-south-1",
  "instanceType":"t3a.large"
}
```


### 2) 가격 추정 데이터를 조회
- 필터 조건에 맞는 한 달 사용 가격 데이터를 조회한다.
- Endpoint: **GET /ant/api/v1/price/info?providerName={providerName}&regionName={regionName}**
- Query Param: providerName, regionName, instanceType, vCpu, memory, osType


### 3) 운영 비용 추정 데이터 업데이트
- 특정한 인스턴스 타입에 대한 가격 데이터를 ant 로 불러와 저장한다. 
- 저장하는 데이터는 현재부터 최대 2주간의 비용 데이터이며, 호출 1건당 운영 비용 0.01$ 가 연결된 aws 계정에 청구된다.
- Endpoint: **POST /ant/api/v1/cost/info**
- request body: 
```json
{
  "migrationId": "1",  ##  추후 해당 id 를 통해 마이그레이션 된 자원정보를 가지고 올 수 있는 것을 고려
  "connectionName": "aws-us-east-1",
  "costResources": [
    {
      "resourceType": "VM",
      "resourceIds": [
        "i-02d5708ec7a17dec4"
      ]
    },
    {
      "resourceType": "VNet",
      "resourceIds": [
      	"eni-06caf883fcb502e34"
      ]
    },
    {
      "resourceType": "DataDisk",
      "resourceIds": [
      	"vol-091712a3a68d9e2f6"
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


### 4) 운영 비용 추정 데이터를 조회
- 필터 조건에 맞는 기간에 대한 운영 추정 비용을 조회한다.
- Endpoint: **GET /ant/api/v1/cost/info?startDate={startDate}&endDate={endDate}&costAggregationType={costAggregationType}&provider={providername}**
- Query Param: startDate(format 2024-09-10), endDate(format 2024-09-15), costAggregationType, providerName, migrationIds, resourceTypes, resourceIds, dateOrder, resourceTypeOrder



