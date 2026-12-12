# 버니비행(bernie-flight) 개인정보 처리방침 / Privacy Policy

**최종 수정일 / Last updated:** 2026-12-12

버니비행(bernie-flight, 이전 이름 keasy)은 대한항공 직원의 ZED 직원 여행을 돕는 Chrome 확장 프로그램입니다. 노선별 좌석 달력, 목적지 날씨, 선택
사항인 AI 여행 추천을 보여 줍니다. 이 방침은 버니비행이 어떤 정보를 다루고 어디로 보내는지 설명합니다.

bernie-flight (버니비행, formerly keasy) is a Chrome extension that helps Korean Air staff plan ZED staff travel. It shows a seat
calendar for a route, the destination's weather, and optional AI trip recommendations. This policy
explains what data bernie-flight handles and where it goes.

## 요약 / The short version

- 사번, 예약, 대기 순번, 설정은 사용자의 브라우저에만 저장됩니다.
  Your employee number, bookings, places in line and settings are stored only in your browser.
- 조회한 항공편의 잔여 좌석과 대기 인원은 개인 정보 없이 Ankylos 서버로 공유되며, 설정에서 끌 수 있습니다.
  Open seats and queue lengths for flights you look up are shared with Ankylos's server, with no
  personal information. You can turn this off.
- AI 기능은 직접 연결한 경우에만, 질문에 답하는 데 필요한 정보를 Google로 보냅니다.
  The AI features send Google the information needed to answer you, and only if you connect them.
- 분석 도구나 광고 추적은 없으며, 정보를 판매하거나 광고에 쓰지 않습니다.
  There are no analytics or advertising trackers, and your data is never sold or used for
  advertising.

## 1. 브라우저 안에만 있는 정보 / Information that stays in your browser

버니비행은 사용자가 이미 로그인한 ZED 사이트(zed.koreanair.com)의 세션을 이용해 항공편, 좌석, 예약, 대기 정보를
불러옵니다. ZED 로그인 쿠키는 그 쿠키를 발급한 ZED로만 전송되며, 버니비행이 쿠키를 읽거나 다른 곳으로 보내지
않습니다. 사번은 ZED 페이지에서 읽어 본인의 예약을 조회할 때 ZED로만 보냅니다.

bernie-flight uses your signed-in session on the ZED site (zed.koreanair.com) to load flights, seats,
bookings and standby queues. Your ZED cookies go only back to ZED, which issued them; bernie-flight doesn't
read them or send them anywhere else. Your employee number is read from the ZED page and sent only
to ZED, to look up your own bookings.

사번, 예약, 대기 순번, 계획한 여행, 설정, 항공편·날씨 캐시는 브라우저의 확장 프로그램 저장소(chrome.storage)에만
저장되며, 아래 2~4항에 적힌 경우 말고는 어디에도 보내지 않습니다. 확장 프로그램을 삭제하거나 저장소를 지우면 함께
삭제됩니다.

Your employee number, bookings, places in line, planned trips, settings, and cached flights and
weather are stored only in the browser's extension storage (chrome.storage), and aren't sent
anywhere except as described in sections 2–4. They're removed when you uninstall bernie-flight or clear
its storage.

## 2. 항공편 정보 공유 / Sharing flight data

"항공편 정보 공유" 설정이 켜져 있으면(기본값: 켜짐), 버니비행은 사용자가 조회한 항공편에 대한 다음 정보를
Ankylos가 운영하는 서버(bernie-flight.ankylos.org)로 보냅니다.

With "Share flight data" on (the default), bernie-flight sends the following about flights you look up to a
server run by Ankylos (bernie-flight.ankylos.org):

- 항공편 번호, 출발·도착 공항, 출발 날짜, 좌석 등급, 출발·도착 시각
  Flight number, origin and destination airports, departure date, cabin, departure and arrival times
- 잔여 좌석 수, 리스팅 인원, 대기 인원 수
  Open seats, number listed, and how many are in the standby queue

보내지 않는 정보 / Not sent: 이름, 사번, 예약 번호, 본인이나 다른 사람의 대기 순번, Google 계정, 그 밖의
개인 정보. Your name, employee number, bookings, your own or anyone else's place in line, your Google
account, or any other personal information.

설치마다 무작위로 만든 식별자가 함께 전송되지만, 과도한 요청을 막는 데만 쓰이며 저장되지 않습니다. 서버는
IP 주소를 저장하지 않습니다. 서버에는 항공편별·날짜별 최신 값 한 건만 남으며, 누가 보냈는지는 기록되지 않습니다.
이 정보는 좌석과 대기 현황이 시간에 따라 어떻게 변하는지 분석하는 데 쓰입니다.

A random identifier made by each install is sent too, but it's used only to limit excessive
requests and is never stored. The server doesn't store IP addresses. It keeps only the latest values
per flight per day, with no record of who sent them. The data is used to study how seat
availability and standby queues change over time.

계정 메뉴의 "항공편 정보 공유"를 끄면 언제든 전송이 멈춥니다.
Turn off "Share flight data" in the account menu to stop sending at any time.

## 3. AI 채팅과 추천 / AI chat and recommendations

AI 기능을 쓰려고 Google 계정을 연결하면, 질문과 그에 답하는 데 필요한 정보가 Google Vertex AI(Gemini)로
전송됩니다. 여기에는 공항, 날짜, 좌석 등급, 잔여 좌석 수가 들어가며, AI 채팅에서 본인의 예약이나 대기 순번을 물으면
예약 번호(PNR)와 상태, 대기 순번과 동반 인원, 계획한 여행도 들어갑니다. AI가 웹 검색이 필요하다고 판단하면 검색어가
Google 검색으로 전송됩니다. 대화 내용은 저장하지 않으며 창을 닫으면 사라집니다. 이름과 사번은 보내지 않습니다. 연결할 때 로그인 서버(keasy-backend, Cloudflare Workers)가 Google
로그인을 마무리하고, 사용 권한을 확인하기 위해 Google 계정 이메일을 확인합니다. 로그인 토큰은 브라우저 세션 동안만
보관되고 브라우저를 닫으면 지워집니다. 연결하지 않으면 아무것도 보내지 않습니다.

If you connect a Google account to use the AI features, your questions and the information needed
to answer them are sent to Google Vertex AI (Gemini). That's airports, dates, cabins and open seats;
when you ask the AI chat about your own bookings or place in line, it also includes your booking
references (PNR) and their status, your place in line and party size, and your planned trips. When
the AI needs to search the web, its search query goes to Google Search. Chats aren't saved: they're
gone when the window closes. Your name and employee number aren't sent. When you
connect, the extension's sign-in server (keasy-backend, on Cloudflare Workers) completes the Google sign-in and
checks your Google account's email address against the list of people allowed to use them. The
sign-in token is kept only for the browser session and is cleared when the browser closes. Nothing
is sent unless you connect.

## 4. 날씨 / Weather

목적지 날씨를 보여 주기 위해 도시 이름과 그 도시의 좌표를 OpenWeather로 보냅니다. 사용자의 위치는 사용하지
않으며, 개인 정보는 포함되지 않습니다.

To show destination weather, city names and the cities' coordinates are sent to OpenWeather. Your
own location is never used, and no personal information is included.

## 5. 수집하지 않는 정보 / What bernie-flight doesn't collect

버니비행은 방문 기록, 다른 웹페이지의 내용, 키 입력, 마우스 동작, 기기 위치, 건강·금융·결제 정보, 개인 메시지를
수집하거나 전송하지 않습니다.

bernie-flight doesn't collect or send your browsing history, the content of other web pages, keystrokes,
mouse activity, device location, health, financial or payment information, or personal messages.

## 6. 제3자 서비스 / Third-party services

각 기능에 필요한 요청은 해당 서비스의 개인정보 처리방침을 따릅니다.
Requests made for these features are subject to those services' own privacy policies:

- 대한항공 ZED / Korean Air ZED (zed.koreanair.com)
- Google Cloud / Vertex AI: https://policies.google.com/privacy
- Cloudflare: https://www.cloudflare.com/privacypolicy/
- OpenWeather: https://openweather.co.uk/privacy-policy

## 7. 방침 변경 / Changes to this policy

이 방침이 바뀌면 위의 최종 수정일을 고칩니다.
If this policy changes, the "Last updated" date above will change.

## 8. 문의 / Contact

개인정보 처리에 관한 문의 / Questions about privacy: Ankylos — ankylos.bernie@gmail.com
