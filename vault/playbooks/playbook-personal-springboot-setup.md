---
id: playbook-personal-springboot-setup
type: playbook
local_type: ""
namespace: personal
title: Spring Boot 프로젝트 초기 셋업 기본값
visibility: public
status: active
confidence: 0.95
created: 2026-06-08
updated: 2026-06-08
tags: [spring-boot, java, jpa, setup, scaffolding, preferences]
edges:
  - { type: part_of, target: pillar-personal-foundation }
summary: Spring Boot 프로젝트를 새로 세팅할 때의 표준 기본값(버전/JDK/빌드설정/필수 의존성).
---

## Body

새 Spring Boot 프로젝트를 세팅할 때 항상 적용하는 기본값.

**스캐폴딩 도구.** [Spring Initializr](https://start.spring.io/)를 기준으로 생성한다.

**버전·런타임.**

- Spring Boot 버전: **항상 최신 안정(stable) 버전**.
- JDK: **25 이상**.
- 설정 파일 포맷: **YAML 선호** (`application.yml`).

**빌드 설정.**

- Group = `com`
- Artifact = `back`

**필수 의존성.**

- **모든 프로젝트 공통 (필수):** Spring Web, Spring Data JPA, H2 Database.
- **자바(Java) Spring일 경우 추가 필수:** Spring Boot DevTools, Lombok.

> 최신 안정 버전은 시간이 지나면 바뀌므로, 실제 생성 시점에 start.spring.io에서 확인할 것.

이 playbook은 root [[pillar-personal-foundation]]의 `part_of`이다.
