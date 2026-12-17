---
layout: post
title: Projects
date: 2026-12-18 01:00:00 +0900
description: >
  Migrating a legacy PHP 5.3 B2B shopping mall to a modern stack, with a full framework upgrade, a mobile redesign and a same-night DNS cutover.
sitemap: false
hide_last_modified: false
categories:
  - projects
---

# [Project] Legacy Shopping Mall Migration — PHP 5.3 쇼핑몰을 최신 환경으로 이전·교체

* toc
{:toc .large-only}

### English
---

## Legacy Shopping Mall Migration

**A small packaging-supplies B2B online store (store name kept private). Dec 2026.**

The store ran on a 10-year-old stack: Youngcart 5.3.3 (a Korean PHP e-commerce framework built on GnuBoard) on PHP 5.3 and MySQL 5.1 — PHP security support for that version ended back in 2014. Product pages took 2.7 seconds on average to open (up to 23 seconds), a spam bot had once posted about 3,700 ads in two hours, and the mobile layout was cut off on modern phones. The goal was to move the whole store to a new host and upgrade the shop software to the latest version without losing a single order, member or post.

### What I did

- **Framework upgrade (5.3.3 → 5.6.62):** Diffed the live code against the stock 5.3.3 release to find the 106 customized files, then re-applied those changes on top of the latest release and made everything run on PHP 8.4 and MySQL 8.0 (strict mode).
- **Keeping old logins working:** Old member passwords were stored with MySQL's removed `PASSWORD()` hash. I verify them in PHP and transparently re-hash to the modern format the next time each member logs in, so nobody had to reset a password.
- **Rehearsed migration:** Ran the full migration twice on the real new server (behind an IP allow-list) before the actual cutover — import, schema upgrade (38 migration steps, 0 errors), then a crawl of all 501 sitemap URLs on both desktop and mobile user agents (all HTTP 200).
- **Data integrity checks:** Exported the live database through a short-lived, token-protected script that deleted itself right after use, then compared row counts table by table (64 tables) before and after the import.
- **DNS & cutover:** The domain registrar's name server was returning NXDOMAIN for some records, so I moved DNS to Cloudflare (DNS-only). On cutover night, a single A-record change switched the site over and could switch it back within minutes.
- **SSL lesson:** On the first attempt the new host had no free certificate, so I rolled back to the old server (no orders lost) and retried later that night. Because the host only issues a certificate once the domain points at it, I requested it right after the DNS change, and the certificate was issued in about a minute.
- **Security:** Spam auto-blocking, login brute-force and attack blocking, and a file-integrity check with a baseline taken right after the migration.
- **SEO & speed:** Per-product titles, descriptions and Open Graph tags, a working sitemap, gzip compression and browser caching. The mobile home page now renders in about 0.3 seconds.
- **Mobile redesign:** A two-column product card layout, quick links, a sticky bottom bar (call, KakaoTalk chat, quote request, cart) and a custom launcher for the chat widget, tested on a real target device viewport (Galaxy S24+).
- **Payments:** Configured the card payment gateway's new API keys, and restored the Naver Pay button that the latest release hides by default.

### Result

The store moved overnight with no lost orders and no downtime beyond a few minutes of certificate issuance. Every page opens faster than before, and the code, migration tools and runbooks are kept in a private repository for future maintenance.

---

### 한국어(Korean)
---

## 오래된 쇼핑몰 이전·최신판 교체

**포장재를 파는 소규모 B2B 쇼핑몰입니다 (업체명은 비공개). 2026년 12월.**

이 쇼핑몰은 10년 가까이 된 환경에서 돌아가고 있었습니다. 영카트 5.3.3(그누보드 기반 쇼핑몰), PHP 5.3, MySQL 5.1이었는데, 이 PHP 버전은 2014년에 이미 보안 지원이 끝났습니다. 상품 페이지는 처음 열 때 평균 2.7초(길게는 23초)가 걸렸고, 스팸 봇이 2시간 만에 광고글 약 3,700건을 올린 적도 있었습니다. 휴대폰에서는 화면이 잘려 보였습니다. 주문, 회원, 게시글을 하나도 잃지 않고 새 호스팅으로 옮기면서 쇼핑몰 프로그램도 최신판으로 바꾸는 것이 목표였습니다.

### 한 일

- **최신판 교체(5.3.3 → 5.6.62):** 운영 중인 코드와 순정 5.3.3을 비교해서 수정된 파일 106개를 찾았습니다. 그 수정 내용을 최신판 위에 다시 맞추고, PHP 8.4와 MySQL 8.0(엄격 모드)에서 동작하도록 고쳤습니다.
- **기존 회원 로그인 유지:** 예전 회원 비밀번호는 지금은 없어진 MySQL `PASSWORD()` 방식으로 저장돼 있었습니다. PHP에서 이 방식을 직접 검사하고, 회원이 다음에 로그인할 때 새 방식으로 바꿔 저장하게 해서 아무도 비밀번호를 다시 만들 필요가 없게 했습니다.
- **실서버 예행연습:** 실제 이전 전에 새 서버에서 IP 제한을 걸어 두고 전체 과정을 두 번 연습했습니다. DB를 넣고 구조 업그레이드(38단계, 오류 0)를 한 뒤, 사이트맵 501개 주소를 PC와 휴대폰 환경으로 모두 열어 봤습니다(전부 정상).
- **데이터 검증:** 운영 DB는 토큰으로 보호하고 쓰자마자 스스로 지워지는 임시 스크립트로 내보냈습니다. 넣기 전과 후에 표 64개의 건수를 하나씩 비교했습니다.
- **DNS와 전환:** 도메인 업체의 네임서버가 일부 레코드를 찾지 못하는 문제가 있어서 Cloudflare(DNS만 사용)로 옮겼습니다. 전환하는 날에는 A 레코드 하나만 바꿔서 사이트를 넘겼고, 문제가 생기면 몇 분 안에 되돌릴 수 있게 해 두었습니다.
- **SSL에서 배운 점:** 첫 시도 때 새 호스팅에 무료 인증서가 없어서 기존 서버로 되돌렸고(주문 손실 없음), 그날 밤 다시 진행했습니다. 이 호스팅은 도메인이 자기 서버를 가리켜야 인증서가 발급되는 구조라서, 주소를 바꾸자마자 신청했고 약 1분 만에 발급됐습니다.
- **보안:** 스팸 자동 차단, 로그인 공격과 해킹 시도 차단, 이전 직후 기준을 잡은 파일 변조 검사를 적용했습니다.
- **검색 노출과 속도:** 상품별 제목·설명·OG 태그, 정상 동작하는 사이트맵, 압축 전송과 브라우저 캐시를 적용했습니다. 휴대폰 첫 화면이 약 0.3초 안에 뜹니다.
- **모바일 화면 개선:** 상품 2열 카드, 바로가기, 화면 아래 고정 버튼줄(전화·카톡상담·견적문의·장바구니), 채팅 위젯 맞춤 버튼을 만들었고, 실제 사용 기기 화면 크기(갤럭시 S24+)로 확인했습니다.
- **결제:** 카드 결제사의 새 API 키를 적용하고, 최신판에서 기본으로 숨겨지는 네이버페이 버튼을 되살렸습니다.

### 결과

주문 손실 없이 하룻밤 만에 이전을 마쳤습니다. 끊긴 시간은 인증서가 발급되기까지 몇 분뿐이었고, 모든 페이지가 예전보다 빨라졌습니다. 코드와 이전 도구, 작업 순서표는 이후 유지보수를 위해 비공개 저장소에 정리해 두었습니다.
