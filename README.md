[index (1).html](https://github.com/user-attachments/files/35967608/index.1.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CS팀 인수인계 포털 (2026.12.31 종결)</title>
  <style>
    :root {
      --bg: #f4f7f6;
      --surface: #ffffff;
      --surface-alt: #f8faf9;
      --primary: #0f5c56;
      --primary-light: #e6f2f1;
      --text: #162022;
      --muted: #5c6b6e;
      --border: #dce4e3;
      --ok-bg: #e3f5ec;
      --ok-fg: #136f43;
      --warn-bg: #fff4db;
      --warn-fg: #946200;
      --danger-bg: #fdeaea;
      --danger-fg: #b42318;
      --info-bg: #e7f0fe;
      --info-fg: #1a56db;
      --radius: 12px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
    }

    header {
      background: linear-gradient(135deg, #0b4642 0%, #146c64 100%);
      color: #fff;
      padding: 24px 20px;
    }

    .wrap {
      max-width: 1120px;
      margin: 0 auto;
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    h1 {
      margin: 0;
      font-size: 1.45rem;
      font-weight: 700;
    }

    .subtitle {
      margin: 6px 0 0;
      color: rgba(255, 255, 255, 0.85);
      font-size: 0.92rem;
    }

    .dday-badge {
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.3);
      padding: 8px 14px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.9rem;
    }

    .toolbar-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 16px;
    }

    button, .btn-link {
      font-family: inherit;
      font-size: 0.86rem;
      font-weight: 600;
      border-radius: 8px;
      border: 1px solid var(--border);
      padding: 8px 12px;
      cursor: pointer;
      background: var(--surface);
      color: var(--text);
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background 0.15s ease, transform 0.1s ease;
    }

    button:hover, .btn-link:hover {
      background: var(--surface-alt);
    }

    button.primary {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    button.primary:hover {
      background: #0b4642;
    }

    button.danger {
      color: var(--danger-fg);
      border-color: #f3c2c2;
      background: #fff8f8;
    }

    main {
      padding: 20px;
    }

    .kpis {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }

    .kpi {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
    }

    .kpi-label {
      font-size: 0.8rem;
      color: var(--muted);
    }

    .kpi-value {
      font-size: 1.45rem;
      font-weight: 700;
      margin-top: 4px;
      color: var(--primary);
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 16px;
      background: var(--surface);
      padding: 12px;
      border-radius: var(--radius);
      border: 1px solid var(--border);
    }

    input[type="text"], input[type="url"], select, textarea {
      font-family: inherit;
      font-size: 0.9rem;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #fff;
      color: var(--text);
    }

    input[type="text"] {
      flex: 1;
      min-width: 200px;
    }

    .rule-banner {
      background: var(--primary-light);
      border: 1px solid #b9dbd7;
      color: var(--primary);
      border-radius: var(--radius);
      padding: 12px 16px;
      margin-bottom: 16px;
      font-size: 0.9rem;
      font-weight: 600;
    }

    .section-block {
      margin-bottom: 22px;
    }

    .section-title {
      font-size: 1.05rem;
      font-weight: 700;
      margin: 0 0 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 12px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }

    .card-title {
      font-weight: 700;
      font-size: 0.98rem;
      margin: 0;
    }

    .owner-pill {
      display: inline-block;
      margin-top: 6px;
      background: var(--surface-alt);
      border: 1px solid var(--border);
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--muted);
    }

    .status-btn {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 700;
      border: 1px solid transparent;
      white-space: nowrap;
    }

    .st-ok { background: var(--ok-bg); color: var(--ok-fg); }
    .st-warn { background: var(--warn-bg); color: var(--warn-fg); }
    .st-danger { background: var(--danger-bg); color: var(--danger-fg); }
    .st-info { background: var(--info-bg); color: var(--info-fg); }

    .card-note {
      margin: 0;
      font-size: 0.88rem;
      color: var(--text);
      white-space: pre-line;
    }

    .card-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .resource-form {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 16px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 10px;
    }

    .resource-form textarea {
      grid-column: 1 / -1;
      min-height: 70px;
    }

    .empty {
      background: var(--surface);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      padding: 24px;
      text-align: center;
      color: var(--muted);
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.82rem;
      padding: 18px 20px 32px;
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <div class="header-top">
        <div>
          <h1>CS팀 인수인계 포털</h1>
          <p class="subtitle">기준 일정: 2026년 12월 31일 마지막 근무 종결 · CS / 정산·리스크 / 제휴 업체·특이건 / 자료 허브</p>
        </div>
        <div class="dday-badge" id="ddayBadge">D-Day 계산 중...</div>
      </div>

      <div class="toolbar-actions">
        <button type="button" id="exportJsonBtn">JSON 내보내기</button>
        <button type="button" id="importJsonBtn">JSON 가져오기</button>
        <input type="file" id="importJsonFile" accept="application/json" style="display:none" />
        <button type="button" class="danger" id="resetDataBtn">초기 데이터로 되돌리기</button>
      </div>
    </div>
  </header>

  <main class="wrap">
    <section class="kpis" id="kpiGrid"></section>

    <nav class="tabs" id="tabBar" aria-label="인수인계 섹션 탭"></nav>

    <div class="filters" id="filterBar">
      <input type="text" id="searchInput" placeholder="업무명, 담당자, 메모 검색..." />
      <select id="ownerFilter">
        <option value="ALL">전체 담당자</option>
      </select>
      <select id="statusFilter">
        <option value="ALL">전체 상태</option>
        <option value="대기">대기</option>
        <option value="진행 중">진행 중</option>
        <option value="완료">완료</option>
        <option value="미정">미정</option>
        <option value="권고">권고</option>
        <option value="확정">확정</option>
        <option value="미완료">미완료</option>
      </select>
    </div>

    <div class="rule-banner">
      제휴 업체 공통 기준: <strong>CS 형규 메인</strong> · <strong>수수료·이벤트 안나 메인</strong> / 환불 동의서 특이 기준: <strong>CS 인입 후 고객이 원내 방문할 경우 CS팀이 핸들</strong>
    </div>

    <div id="contentArea"></div>
  </main>

  <footer>
    브라우저 상태 변경 및 자료 허브 추가 내역은 로컬(localStorage)에 저장되며, 모든 접속자에게 기본 반영하려면 HTML 초기 데이터를 업데이트하세요.
  </footer>

  <script>
    const STORAGE_KEY = "cs_handover_portal_v4";
    const END_DATE = "2026-12-31";
    const MARKVIEW_URL = "https://docs.google.com/spreadsheets/d/1VVetBoxvT_luWuz1FncfuvwxUSjHtxg4uwbfVqfjXrw/edit?gid=606337068#gid=606337068";

    const INITIAL_ITEMS = [
      {
        id: "cs-1",
        category: "CS 업무",
        title: "매뉴얼 및 에스컬레이션 공유",
        owner: "CS팀 전원",
        status: "대기",
        note: "기존 매뉴얼 그대로 유지. 컴플레인 발생 시 CS방 무조건 공유. 모르는 시술 또는 불확실한 부분 있을 경우 이 또한 CS방에 공유."
      },
      {
        id: "cs-2",
        category: "CS 업무",
        title: "마크뷰 (PDF / 피부성분 / 오류 메모)",
        owner: "코디팀 / CS팀",
        status: "대기",
        note: "마크뷰 PDF는 코디팀, 피부성분은 CS팀. 마크뷰 오류(피부타입 잘못 캡쳐될 때 또는 오발송) 시 코디팀 소통 필요 & 마크뷰 시트 메모해두기(예: 오발송/유진확인).",
        link: MARKVIEW_URL,
        linkLabel: "마크뷰 시트 열기 ↗"
      },
      {
        id: "cs-3",
        category: "CS 업무",
        title: "DB 보고",
        owner: "와루",
        status: "대기",
        note: "오픈보고: 상담 / 마감보고: 예약 기준으로 매월 말에 취합. 취합 후 안나팀장님 전달 필요."
      },
      {
        id: "cs-4",
        category: "CS 업무",
        title: "스케줄 관리",
        owner: "와루",
        status: "대기",
        note: "근무 및 운영 스케줄 담당 관리.\n오픈: 월금토일 9시 / 화수목 9시30분\n마감: 평일10시30분 / 마감10시"
      },
      {
        id: "cs-5",
        category: "CS 업무",
        title: "환불 동의서",
        owner: "CS팀 / 코디팀",
        status: "대기",
        note: "동의서 파일 유진 -> CS + 코디 공유 예정.\n원내 발생 컴플레인은 코디팀 작성 후 핸들.\nCS 인입 컴플레인은 CS팀 작성 후 핸들.\n★ CS 인입 후 고객이 원내 방문할 경우 CS팀이 핸들."
      },
      {
        id: "cs-6",
        category: "CS 업무",
        title: "고객 컴플레인 OR 이슈",
        owner: "형규",
        status: "대기",
        note: "고객 컴플레인 또는 이슈 1차 대응 및 트래킹 담당."
      },
      {
        id: "cs-7",
        category: "CS 업무",
        title: "시술 만족도 & 컴플 (간단정리) 시트",
        owner: "형규",
        status: "대기",
        note: "시술 만족도 및 컴플레인 간단정리 시트 업데이트 담당."
      },
      {
        id: "etc-1",
        category: "그 외 업무",
        title: "베타 합본 정리",
        owner: "담당자 확인필요",
        status: "미정",
        note: "담당자 확인 필요. 원본 시트·취합 기준 및 담당자 지정 필요."
      },
      {
        id: "etc-2",
        category: "그 외 업무",
        title: "카드분쟁시트",
        owner: "담당자 확인필요",
        status: "미정",
        note: "담당자 확인 필요. 증빙 제출 기한 및 처리·승인 주체 지정 필요."
      },
      {
        id: "etc-3",
        category: "그 외 업무",
        title: "고객 컴플 & 합의서 관리",
        owner: "담당자 확인필요",
        status: "미정",
        note: "담당자 확인 필요. 형규 님 컴플레인 대응과의 역할 경계 및 합의서 관리 주체 확인."
      },
      {
        id: "etc-4",
        category: "그 외 업무",
        title: "미수납 & 결제오류건",
        owner: "담당자 확인필요",
        status: "미정",
        note: "담당자 확인 필요. 재결제 안내 및 입금·오류 대조 담당 지정 필요."
      },
      {
        id: "etc-5",
        category: "그 외 업무",
        title: "계좌 이체 진행건",
        owner: "코디팀 (권고)",
        status: "권고",
        note: "코디팀 진행하는게 좋을듯합니다.\nㄴ 데스크방에 현재 고객 성함, 금액 업로드중.\nㄴ 1차 기입 후 월말, 후성원장님 입금확인필요."
      },
      {
        id: "etc-6",
        category: "그 외 업무",
        title: "환불건 (실행·정산)",
        owner: "담당자 확인필요",
        status: "미정",
        note: "담당자 확인 필요.\nㄴ 정산방 초대되어있는 분이 핸들하는걸 권유."
      },
      {
        id: "etc-7",
        category: "그 외 업무",
        title: "OT & 지각 정리",
        owner: "형규",
        status: "확정",
        note: "OT 및 지각 현황 취합·정리 담당."
      },
      {
        id: "prt-1",
        category: "제휴 업체·특이건",
        title: "크리에트립",
        owner: "안나 (CS: 형규)",
        status: "대기",
        note: "메인: 안나 / CS: 형규 (수수료·이벤트 안나 메인, CS 형규 메인 기준)"
      },
      {
        id: "prt-2",
        category: "제휴 업체·특이건",
        title: "레드테이블",
        owner: "안나 (CS: 형규)",
        status: "대기",
        note: "메인: 안나 / CS: 형규"
      },
      {
        id: "prt-3",
        category: "제휴 업체·특이건",
        title: "롤렌스",
        owner: "제희S",
        status: "대기",
        note: "담당: 제희S"
      },
      {
        id: "prt-4",
        category: "제휴 업체·특이건",
        title: "MEDAVE",
        owner: "안나 (CS: 형규)",
        status: "대기",
        note: "메인: 안나 / CS: 형규"
      },
      {
        id: "prt-5",
        category: "제휴 업체·특이건",
        title: "캐세이",
        owner: "안나 / 와루, 시은",
        status: "대기",
        note: "현 담당자 안나 유지, 그 외 와루, 시은 (동일)"
      },
      {
        id: "prt-6",
        category: "제휴 업체·특이건",
        title: "ROAM",
        owner: "안나 (CS: 형규)",
        status: "대기",
        note: "메인: 안나 / CS: 형규"
      },
      {
        id: "prt-7",
        category: "제휴 업체·특이건",
        title: "프리큐티",
        owner: "안나 (CS: 형규)",
        status: "대기",
        note: "메인: 안나 / CS: 형규"
      },
      {
        id: "prt-8",
        category: "제휴 업체·특이건",
        title: "BYOU",
        owner: "안나 (CS: 형규)",
        status: "대기",
        note: "메인: 안나 / CS: 형규"
      },
      {
        id: "prt-9",
        category: "제휴 업체·특이건",
        title: "신용카드 건",
        owner: "제희S",
        status: "진행 중",
        note: "담당: 제희S · 히스토리 및 진행 현황 인수인계 필요."
      },
      {
        id: "prt-10",
        category: "제휴 업체·특이건",
        title: "KELLY 의료사고 건",
        owner: "제희S",
        status: "진행 중",
        note: "담당: 제희S · 현재 KELLY VS 보험사 진행중으로 사실 종결된거나 마찬가지이나, 초대필요."
      },
      {
        id: "chk-1",
        category: "이관 체크리스트",
        title: "미정 5건 담당자 확정",
        owner: "실장님·원장님·유진",
        status: "미완료",
        note: "베타 합본 정리, 카드분쟁시트, 고객 컴플 & 합의서 관리, 미수납 & 결제오류건, 환불건 담당자 지정."
      },
      {
        id: "chk-2",
        category: "이관 체크리스트",
        title: "정산방 초대 세팅",
        owner: "환불 담당자",
        status: "미완료",
        note: "환불건(실행·정산) 처리할 인원이 정산방에 초대되어 있는지 확인."
      },
      {
        id: "chk-3",
        category: "이관 체크리스트",
        title: "KELLY 의료사고 건 관련 방·문서 초대",
        owner: "제희S",
        status: "미완료",
        note: "KELLY VS 보험사 진행 내역 및 히스토리 확인을 위한 초대 완료."
      },
      {
        id: "chk-4",
        category: "이관 체크리스트",
        title: "환불 동의서 파일 공유 (CS + 코디)",
        owner: "유진 -> CS팀 / 코디팀",
        status: "미완료",
        note: "동의서 파일 공유 및 원내/CS 인입/CS 인입 후 원내 방문 시 핸들 기준 안내."
      },
      {
        id: "chk-5",
        category: "이관 체크리스트",
        title: "월말 DB 취합 전달 및 계좌이체 입금 확인 루틴",
        owner: "와루 · 안나팀장님 · 코디팀 · 후성원장님",
        status: "미완료",
        note: "DB 보고 매월 말 취합 후 안나팀장님 전달, 계좌 이체 건 데스크방 업로드 후 월말 후성원장님 입금 확인."
      }
    ];

    const INITIAL_RESOURCES = [
  {
    "id": "res-1796626892710",
    "name": "시술 컴플 + 만족도 시트",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1XKPa7XL6DT8bS6f_7otLWyMSB7RUKUzvhQq8t_v6Ylg/edit?gid=0#gid=0",
    "desc": "CS 팀 전용 시트\n(개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626829865",
    "name": "[F] 환불건",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1f5c-qHQapiorVH8-V846zMRazL3V7FzG/edit?gid=1610160177#gid=1610160177",
    "desc": "보안으로 담당자만 사용.\n(제희S, 후성원장님 모두 개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626818983",
    "name": "[F] 고객 컴플레인 OR 이슈 (CS팀 합본)",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1evrxu4odEWwmol58Jsjj3kF4uBlG3M3M/edit?gid=1610160177#gid=1610160177",
    "desc": "CS 팀 전용 컴플&이슈 시트\n(개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626787621",
    "name": "[F] 계좌이체 진행건",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1SrKdyW_CkLTBGscBGvZJUHWDdl9ntDOw/edit?gid=1610160177#gid=1610160177",
    "desc": "보안으로 담당자만 사용.\n(제희S, 후성원장님 모두 개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626777284",
    "name": "[F] 미수납, 결제오류건 모음",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1k6kAZyOmX3HLKTK6CECNbJD1Dz_FHz-e/edit?gid=1610160177#gid=1610160177",
    "desc": "보안으로 담당자만 사용.\n(제희S, 후성원장님 모두 개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626763758",
    "name": "[F] 고객 컴플레인,환불 및 합의서 관리",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1vK9ibOTS4RgyV8KXL-qTrGX0fDYGTmV7/edit?gid=1610160177#gid=1610160177",
    "desc": "보안으로 담당자만 사용.\n(제희S, 후성원장님 모두 개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626746639",
    "name": "[F] 포레나 카드 분쟁 시트",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/17IqGpMnZWR7c3G9YscK1POufqfm1qw6P9itRSdZ_bmE/edit?gid=1905272188#gid=1905272188",
    "desc": "보안으로 담당자만 사용.\n(제희S, 후성원장님 모두 개인 구글 아이디 사용중)"
  },
  {
    "id": "res-1796626682764",
    "name": "[F] 베타_정리_합본(영어,중국,일본,태국)",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1rN-ecNodXNaRvK5RRH_9A9ydzsdrc9z-Md9PFiyUerE/edit?gid=1476282215#gid=1476282215",
    "desc": "영어,태국,일본 모두 접속 가능.\n(중국은 미사용)"
  },
  {
    "id": "res-1796626650644",
    "name": "포레나의원 공식 동의서 모음",
    "type": "시트",
    "url": "https://docs.google.com/document/d/1t2-flfuXMTFYheYd8mI1TEsH6xwnqwpmEvOxAy9DOJ4/edit?tab=t.0",
    "desc": "코디+CS 공유 완료 / 필요 시 해당 링크에서 다운로드 받아서 사용해주세요"
  },
  {
    "id": "res-1796626613091",
    "name": "영어CS 응대 시트",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1ByeSGom0p2H5BWAYkkCp2ow56nMhI9ss7sAIsWQi1L4/edit?gid=0#gid=0",
    "desc": "영어 CS팀 모두 접속 (개인 구글 메일 사용)"
  },
  {
    "id": "res-1796626578788",
    "name": "CS팀 스케줄",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1c1APINS2IASXo1c-PcVG3hWtNK8LyZZtjb0OAE4ekcA/edit?gid=1645820954#gid=1645820954",
    "desc": ""
  },
  {
    "id": "res-1796626561683",
    "name": "VIP 시트",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1SBwaOF6OIQRpQNVGTAbqB_R1Hp4KhSXrf0LA--vmmWQ/edit?gid=0#gid=0",
    "desc": "VIP 고객 모음\n코디 (이정섭,박상준) 및 CS인원 전체 확인가능. (개인 구글 메일 사용)"
  },
  {
    "id": "res-1796626477627",
    "name": "WhatClinic",
    "type": "시트",
    "url": "https://www.whatclinic.com/crm/",
    "desc": "영어 고객 유치 업체"
  },
  {
    "id": "res-1796626457381",
    "name": "VIP 의전서비스",
    "type": "시트",
    "url": "https://gtf.lane4.biz/",
    "desc": "이슈 발생 시, 글로벌택스프리 연락하면 됩니다.\n황의성 대리 : 010-6357-0782"
  },
  {
    "id": "res-1796626405702",
    "name": "레드테이블",
    "type": "시트",
    "url": "https://dms.redtable.global/settlement/1631270/2026-05",
    "desc": "영어 고객 유치 업체"
  },
  {
    "id": "res-1796626351393",
    "name": "캐세이",
    "type": "시트",
    "url": "https://backoffice.asiamiles.com/amptnr-frontend/",
    "desc": ""
  },
  {
    "id": "res-1796626331129",
    "name": "부키메드",
    "type": "시트",
    "url": "https://partner.bookimed.com/en/auth/login?redirectUrl=aHR0cHM6Ly9wYXJ0bmVyLmJvb2tpbWVkLmNvbS9lbi9MSy9wdWJsaWNhdGlvbnM%3D",
    "desc": ""
  },
  {
    "id": "res-1796626313409",
    "name": "크리에트립 어드민",
    "type": "시트",
    "url": "https://partner.creatrip.com/",
    "desc": ""
  },
  {
    "id": "res-1",
    "name": "마크뷰 시트 (피부타입 오류·오발송 메모)",
    "type": "시트",
    "url": "https://docs.google.com/spreadsheets/d/1VVetBoxvT_luWuz1FncfuvwxUSjHtxg4uwbfVqfjXrw/edit?gid=606337068#gid=606337068",
    "desc": "피부타입 오캡쳐·오발송 시 코디팀 소통 후 메모 남기는 시트 (예: 오발송/유진확인)"
  },
  {
    "id": "res-2",
    "name": "CS방 (컴플레인·모르는 시술·불확실한 안내 공유)",
    "type": "채팅방",
    "url": "",
    "desc": "컴플레인 발생 및 모르는 시술·불확실한 부분 발생 시 즉시 공유하는 채널"
  },
  {
    "id": "res-3",
    "name": "데스크방 (계좌 이체 고객 성함·금액 업로드)",
    "type": "채팅방",
    "url": "",
    "desc": "계좌 이체 진행건 고객 성함·금액 업로드 공간 (월말 후성원장님 입금 확인 연계)"
  },
  {
    "id": "res-4",
    "name": "정산방 (환불 실행·정산 처리)",
    "type": "채팅방",
    "url": "",
    "desc": "환불건 핸들 권고 대상 인원 초대 필요"
  }
];

    const TABS = ["전체", "CS 업무", "그 외 업무", "제휴 업체·특이건", "이관 체크리스트", "자료 허브"];

    const STATUS_CYCLE = {
      "대기": "진행 중",
      "진행 중": "완료",
      "완료": "대기",
      "미정": "권고",
      "권고": "확정",
      "확정": "미정",
      "미완료": "완료"
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return { items: structuredClone(INITIAL_ITEMS), resources: structuredClone(INITIAL_RESOURCES) };
        const parsed = JSON.parse(raw);
        return {
          items: Array.isArray(parsed.items) ? parsed.items : structuredClone(INITIAL_ITEMS),
          resources: Array.isArray(parsed.resources) ? parsed.resources : structuredClone(INITIAL_RESOURCES)
        };
      } catch {
        return { items: structuredClone(INITIAL_ITEMS), resources: structuredClone(INITIAL_RESOURCES) };
      }
    }

    let state = loadState();
    let activeTab = "전체";

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function updateDDay() {
      const now = new Date();
      const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
      const [y, m, d] = END_DATE.split("-").map(Number);
      const target = new Date(y, m - 1, d);
      const diff = Math.round((target - today) / (1000 * 60 * 60 * 24));
      const badge = document.getElementById("ddayBadge");
      if (diff > 0) badge.textContent = `종료일까지 D-${diff} (${END_DATE})`;
      else if (diff === 0) badge.textContent = `오늘 최종 근무일 (${END_DATE})`;
      else badge.textContent = `종결일 경과 D+${Math.abs(diff)} (${END_DATE})`;
    }

    function statusBadgeClass(status) {
      if (status === "완료" || status === "확정") return "st-ok";
      if (status === "미정" || status === "미완료") return "st-danger";
      if (status === "진행 중" || status === "권고") return "st-warn";
      return "st-info";
    }

    function renderKPIs() {
      const total = state.items.length;
      const done = state.items.filter((i) => i.status === "완료" || i.status === "확정").length;
      const undecided = state.items.filter((i) => i.status === "미정").length;
      const incomplete = state.items.filter((i) => i.status === "미완료").length;

      document.getElementById("kpiGrid").innerHTML = `
        <div class="kpi"><div class="kpi-label">전체 인수인계 항목</div><div class="kpi-value">${total}건</div></div>
        <div class="kpi"><div class="kpi-label">완료 / 확정</div><div class="kpi-value">${done}건</div></div>
        <div class="kpi"><div class="kpi-label">담당자 확인 필요(미정)</div><div class="kpi-value">${undecided}건</div></div>
        <div class="kpi"><div class="kpi-label">체크리스트 미완료</div><div class="kpi-value">${incomplete}건</div></div>
      `;
    }

    function renderTabs() {
      const bar = document.getElementById("tabBar");
      bar.innerHTML = TABS.map(
        (tab) => `<button type="button" class="tab-btn ${tab === activeTab ? "active" : ""}" data-tab="${tab}">${tab}</button>`
      ).join("");

      bar.querySelectorAll(".tab-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          activeTab = btn.dataset.tab;
          renderAll();
        });
      });
    }

    function renderOwnerOptions() {
      const select = document.getElementById("ownerFilter");
      const prev = select.value;
      const owners = [...new Set(state.items.map((i) => i.owner))];
      select.innerHTML =
        `<option value="ALL">전체 담당자</option>` +
        owners.map((o) => `<option value="${escapeHtml(o)}">${escapeHtml(o)}</option>`).join("");
      if (owners.includes(prev)) select.value = prev;
    }

    function escapeHtml(str) {
      return String(str || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function renderResourceHub(area) {
      const listHtml = state.resources.length
        ? state.resources
            .map(
              (r) => `
          <div class="card">
            <div>
              <div class="card-top">
                <h3 class="card-title">${escapeHtml(r.name)}</h3>
                <span class="status-btn st-info">${escapeHtml(r.type || "자료")}</span>
              </div>
              <p class="card-note" style="margin-top:8px;">${escapeHtml(r.desc || "")}</p>
            </div>
            <div class="card-actions">
              ${
                r.url
                  ? `<a class="btn-link" href="${escapeHtml(r.url)}" target="_blank" rel="noopener noreferrer">링크 열기 ↗</a>`
                  : `<span class="owner-pill">링크 미등록</span>`
              }
              <button type="button" class="danger del-res-btn" data-id="${escapeHtml(r.id)}">삭제</button>
            </div>
          </div>`
            )
            .join("")
        : `<div class="empty">등록된 자료가 없습니다. 위 양식에서 시트·방·양식·메모를 추가해 보세요.</div>`;

      area.innerHTML = `
        <form class="resource-form" id="addResourceForm">
          <input type="text" id="resName" placeholder="자료명 (예: 환불 동의서 양식)" required />
          <select id="resType">
            <option value="시트">시트</option>
            <option value="채팅방">채팅방</option>
            <option value="양식">양식</option>
            <option value="메모">메모</option>
          </select>
          <input type="url" id="resUrl" placeholder="링크 URL (선택, https://...)" />
          <textarea id="resDesc" placeholder="설명 또는 메모 (예: 유진 -> CS + 코디 공유 예정)"></textarea>
          <div style="grid-column: 1 / -1;">
            <button type="submit" class="primary">+ 자료 허브에 추가</button>
          </div>
        </form>
        <div class="cards">${listHtml}</div>
      `;

      document.getElementById("addResourceForm").addEventListener("submit", (e) => {
        e.preventDefault();
        const name = document.getElementById("resName").value.trim();
        const type = document.getElementById("resType").value;
        const url = document.getElementById("resUrl").value.trim();
        const desc = document.getElementById("resDesc").value.trim();
        if (!name) return;

        state.resources.unshift({
          id: "res-" + Date.now(),
          name,
          type,
          url,
          desc
        });
        saveState();
        renderResourceHub(area);
      });

      area.querySelectorAll(".del-res-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.resources = state.resources.filter((r) => r.id !== btn.dataset.id);
          saveState();
          renderResourceHub(area);
        });
      });
    }

    function renderItems(area) {
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const ownerVal = document.getElementById("ownerFilter").value;
      const statusVal = document.getElementById("statusFilter").value;

      const filtered = state.items.filter((item) => {
        if (activeTab !== "전체" && item.category !== activeTab) return false;
        if (ownerVal !== "ALL" && item.owner !== ownerVal) return false;
        if (statusVal !== "ALL" && item.status !== statusVal) return false;
        if (q) {
          const hay = `${item.title} ${item.owner} ${item.note} ${item.category}`.toLowerCase();
          if (!hay.includes(q)) return false;
        }
        return true;
      });

      if (!filtered.length) {
        area.innerHTML = `<div class="empty">조건에 맞는 인수인계 항목이 없습니다.</div>`;
        return;
      }

      const groups = activeTab === "전체"
        ? ["CS 업무", "그 외 업무", "제휴 업체·특이건", "이관 체크리스트"]
        : [activeTab];

      area.innerHTML = groups
        .map((cat) => {
          const list = filtered.filter((i) => i.category === cat);
          if (!list.length) return "";
          return `
            <section class="section-block">
              <div class="section-title"><span>${escapeHtml(cat)} (${list.length})</span></div>
              <div class="cards">
                ${list
                  .map(
                    (item) => `
                  <article class="card">
                    <div>
                      <div class="card-top">
                        <h3 class="card-title">${escapeHtml(item.title)}</h3>
                        <button type="button" class="status-btn ${statusBadgeClass(item.status)} cycle-btn" data-id="${escapeHtml(item.id)}" title="클릭하여 상태 변경">
                          ${escapeHtml(item.status)}
                        </button>
                      </div>
                      <span class="owner-pill">담당: ${escapeHtml(item.owner)}</span>
                      <p class="card-note" style="margin-top:8px;">${escapeHtml(item.note)}</p>
                    </div>
                    ${
                      item.link
                        ? `<div class="card-actions">
                            <a class="btn-link" href="${escapeHtml(item.link)}" target="_blank" rel="noopener noreferrer">${escapeHtml(item.linkLabel || "시트 열기 ↗")}</a>
                           </div>`
                        : ""
                    }
                  </article>`
                  )
                  .join("")}
              </div>
            </section>`;
        })
        .join("");

      area.querySelectorAll(".cycle-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const target = state.items.find((i) => i.id === btn.dataset.id);
          if (!target) return;
          target.status = STATUS_CYCLE[target.status] || "대기";
          saveState();
          renderKPIs();
          renderItems(area);
        });
      });
    }

    function renderAll() {
      updateDDay();
      renderKPIs();
      renderTabs();
      renderOwnerOptions();

      const filterBar = document.getElementById("filterBar");
      const area = document.getElementById("contentArea");

      if (activeTab === "자료 허브") {
        filterBar.style.display = "none";
        renderResourceHub(area);
      } else {
        filterBar.style.display = "flex";
        renderItems(area);
      }
    }

    document.getElementById("searchInput").addEventListener("input", () => {
      if (activeTab !== "자료 허브") renderItems(document.getElementById("contentArea"));
    });
    document.getElementById("ownerFilter").addEventListener("change", () => {
      if (activeTab !== "자료 허브") renderItems(document.getElementById("contentArea"));
    });
    document.getElementById("statusFilter").addEventListener("change", () => {
      if (activeTab !== "자료 허브") renderItems(document.getElementById("contentArea"));
    });

    document.getElementById("exportJsonBtn").addEventListener("click", () => {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "cs-handover-2026-12-31.json";
      a.click();
      URL.revokeObjectURL(url);
    });

    document.getElementById("importJsonBtn").addEventListener("click", () => {
      document.getElementById("importJsonFile").click();
    });

    document.getElementById("importJsonFile").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (Array.isArray(parsed.items)) {
            state = {
              items: parsed.items,
              resources: Array.isArray(parsed.resources) ? parsed.resources : state.resources
            };
            saveState();
            renderAll();
          }
        } catch {
          alert("올바른 JSON 파일이 아닙니다.");
        }
      };
      reader.readAsText(file);
      e.target.value = "";
    });

    document.getElementById("resetDataBtn").addEventListener("click", () => {
      if (!confirm("저장된 변경 내용을 지우고 초기 인수인계 데이터로 되돌릴까요?")) return;
      state = { items: structuredClone(INITIAL_ITEMS), resources: structuredClone(INITIAL_RESOURCES) };
      saveState();
      renderAll();
    });

    renderAll();
  </script>
</body>
</html>
