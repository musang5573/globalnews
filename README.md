import os
import urllib.parse
from datetime import datetime, timedelta, timezone

import feedparser
import streamlit as st

try:
    import anthropic
except ImportError:
    anthropic = None

# ─────────────────────────────────────────────
# 기본 설정
# ─────────────────────────────────────────────
st.set_page_config(page_title="글로벌 뉴스 대시보드", page_icon="🌏", layout="wide")

# ── 간단한 비밀번호 잠금 ──
def check_password():
    if st.session_state.get("auth_ok"):
        return True
        
    st.markdown("## 🔒 글로벌 뉴스 대시보드")
    st.caption("외부인의 무단 API 사용을 막기 위해 비밀번호를 입력해 주세요.")
    
    pw = st.text_input("비밀번호", type="password")
    if pw:
        # Streamlit Cloud의 Secrets에 설정한 비밀번호와 비교
        if pw == st.secrets.get("APP_PASSWORD", "1234"): 
            st.session_state["auth_ok"] = True
            st.rerun()
        else:
            st.error("비밀번호가 틀렸습니다.")
    return False

if not check_password():
    st.stop()

KST = timezone(timedelta(hours=9))
CATEGORIES = ["🏛️ 정치", "💰 경제", "🛡️ 국방"]

# 사용할 Claude 모델
MODEL_OPTIONS = {
    "빠르고 저렴 (Haiku)": "claude-haiku-4-5",
    "균형 (Sonnet)": "claude-sonnet-4-5",
}

COUNTRIES = {
    "🇰🇷 한국": {
        "ko": {
            "🏛️ 정치": "(국회 OR 대통령실 OR 여당 OR 야당 OR 선거) 정치",
            "💰 경제": "(한국은행 OR 코스피 OR 수출 OR 금리 OR 환율) 경제",
            "🛡️ 국방": "(국방부 OR 합참 OR 한미연합 OR 북한 미사일 OR 방산)",
        },
        "local": None,
    },
    "🇺🇸 미국": {
        "ko": {
            "🏛️ 정치": "미국 (백악관 OR 의회 OR 대통령 OR 선거) 정치",
            "💰 경제": "미국 (연준 OR 금리 OR 관세 OR 뉴욕증시) 경제",
            "🛡️ 국방": "미국 (국방부 OR 펜타곤 OR 미군 OR 안보)",
        },
        "local": {
            "lang": ("en-US", "US", "US:en"),
            "🏛️ 정치": "US politics (White House OR Congress OR Senate)",
            "💰 경제": "US economy (Federal Reserve OR inflation OR tariffs OR Wall Street)",
            "🛡️ 국방": "US defense (Pentagon OR military OR national security)",
        },
    },
    "🇯🇵 일본": {
        "ko": {
            "🏛️ 정치": "일본 (총리 OR 자민당 OR 국회 OR 선거) 정치",
            "💰 경제": "일본 (엔화 OR 일본은행 OR 닛케이 OR 금리) 경제",
            "🛡️ 국방": "일본 (자위대 OR 방위성 OR 방위비 OR 안보)",
        },
        "local": {
            "lang": ("ja", "JP", "JP:ja"),
            "🏛️ 정치": "政治 (首相 OR 国会 OR 自民党 OR 選挙)",
            "💰 경제": "経済 (日銀 OR 円相場 OR 日経平均 OR 金利)",
            "🛡️ 국방": "防衛 (自衛隊 OR 防衛省 OR 安全保障)",
        },
    },
    "🇨🇳 중국": {
        "ko": {
            "🏛️ 정치": "중국 (시진핑 OR 공산당 OR 전인대 OR 외교부) 정치",
            "💰 경제": "중국 (위안화 OR 인민은행 OR 경기 OR 수출) 경제",
            "🛡️ 국방": "중국 (인민해방군 OR 대만 OR 남중국해 OR 군사)",
        },
        "local": {
            "lang": ("zh-CN", "CN", "CN:zh-Hans"),
            "🏛️ 정치": "中国 政治 (习近平 OR 中共 OR 外交部)",
            "💰 경제": "中国 经济 (人民银行 OR 人民币 OR GDP OR 出口)",
            "🛡️ 국방": "中国 国防 (解放军 OR 国防部 OR 军事)",
        },
    },
    "🇪🇺 유럽": {
        "ko": {
            "🏛️ 정치": "(EU OR 유럽연합 OR 독일 OR 프랑스 OR 영국) 정치",
            "💰 경제": "(유럽중앙은행 OR ECB OR 유로존 OR 유럽 증시) 경제",
            "🛡️ 국방": "(NATO OR 나토 OR 유럽 국방 OR 우크라이나 전쟁)",
        },
        "local": {
            "lang": ("en-GB", "GB", "GB:en"),
            "🏛️ 정치": "Europe politics (EU OR European Commission OR Germany OR France OR UK)",
            "💰 경제": "Eurozone economy (ECB OR euro OR European markets)",
            "🛡️ 국방": "Europe defence (NATO OR Ukraine war OR military spending)",
        },
    },
}

# ─────────────────────────────────────────────
# 뉴스 가져오기
# ─────────────────────────────────────────────
def build_url(query, days, lang=("ko", "KR", "KR:ko")):
    hl, gl, ceid = lang
    q = urllib.parse.quote(f"{query} when:{days}d")
    return f"https://news.google.com/rss/search?q={q}&hl={hl}&gl={gl}&ceid={ceid}"


@st.cache_data(ttl=600, show_spinner=False)
def fetch_news(url, limit):
    feed = feedparser.parse(url)
    items = []
    for e in feed.entries[:limit]:
        title = e.get("title", "")
        source = e.get("source", {}).get("title", "")
        if source and title.endswith(f" - {source}"):
            title = title[: -len(f" - {source}")]
        published = None
        if e.get("published_parsed"):
            published = datetime(*e.published_parsed[:6], tzinfo=timezone.utc).astimezone(KST)
        items.append({"title": title, "link": e.get("link", ""),
                      "source": source, "published": published})
    items.sort(key=lambda x: x["published"] or datetime.min.replace(tzinfo=KST), reverse=True)
    return items


def time_ago(dt):
    if not dt:
        return ""
    diff = datetime.now(KST) - dt
    if diff < timedelta(hours=1):
        return f"{int(diff.total_seconds() // 60)}분 전"
    if diff < timedelta(days=1):
        return f"{int(diff.total_seconds() // 3600)}시간 전"
    return dt.strftime("%m/%d %H:%M")


# ─────────────────────────────────────────────
# AI 요약
# ─────────────────────────────────────────────
SYSTEM_PROMPT = (
    "당신은 국제 정치·경제·안보 전문 뉴스 에디터입니다. "
    "주어진 기사 제목 목록만 근거로 요약하고, 제목에 없는 사실을 지어내지 마세요. "
    "외국어 제목도 반드시 한국어로 요약하세요. 중립적이고 간결한 보도체로 작성하세요."
)


def get_api_key(sidebar_key):
    if sidebar_key:
        return sidebar_key
    try:
        if "ANTHROPIC_API_KEY" in st.secrets:
            return st.secrets["ANTHROPIC_API_KEY"]
    except Exception:
        pass
    return os.environ.get("ANTHROPIC_API_KEY", "")


def headlines_text(news):
    return "\n".join(f"- {n['title']} ({n['source']})" for n in news)


@st.cache_data(ttl=1800, show_spinner=False)
def ai_summarize(api_key, model, task, headlines):
    client = anthropic.Anthropic(api_key=api_key)
    resp = client.messages.create(
        model=model,
        max_tokens=800,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": f"{task}\n\n[기사 제목 목록]\n{headlines}"}],
    )
    return "".join(b.text for b in resp.content if b.type == "text")


def category_task(country, cat):
    return (
        f"다음은 {country}의 '{cat}' 분야 최신 기사 제목입니다. 아래 형식으로 작성하세요.\n\n"
        "**📌 3줄 요약**\n1. ...\n2. ...\n3. ...\n\n"
        "**🏷️ 키워드:** 키워드1, 키워드2, 키워드3"
    )


def briefing_task(country):
    return (
        f"다음은 {country}의 정치·경제·국방 분야 최신 기사 제목입니다. "
        "아래 형식으로 종합 브리핑을 작성하세요.\n\n"
        "### 🧭 오늘의 핵심 (2~3문장)\n"
        "### 🏛️ 정치 / 💰 경제 / 🛡️ 국방 (분야별 1~2줄)\n"
        "### 🇰🇷 한국에 미치는 영향 (해당되는 경우, 1~2줄)\n"
        "### 👀 주목할 포인트 (1줄)"
    )


def run_summary(state_key, task, headlines, api_key, model):
    try:
        with st.spinner("AI가 요약하는 중..."):
            st.session_state[state_key] = ai_summarize(api_key, model, task, headlines)
    except Exception as e:
        st.session_state[state_key] = f"⚠️ 요약 실패: {e}"


# ─────────────────────────────────────────────
# 사이드바
# ─────────────────────────────────────────────
with st.sidebar:
    st.header("⚙️ 설정")
    source_mode = st.radio("기사 언어", ["한국어 기사", "현지 언론"], index=0)
    days = st.select_slider("기간", options=[1, 3, 7], value=1,
                            format_func=lambda d: f"최근 {d}일")
    limit = st.slider("분야별 기사 수", 5, 30, 10)
    keyword = st.text_input("🔍 추가 키워드 (선택)", placeholder="예: 반도체, 관세")

    st.divider()
    st.subheader("🤖 AI 요약")
    ai_on = st.toggle("AI 요약 사용", value=True)
    model_label = st.selectbox("모델", list(MODEL_OPTIONS.keys()))
    model = MODEL_OPTIONS[model_label]
    sidebar_key = st.text_input("API 키 (선택)", type="password",
                                help="환경 변수나 secrets.toml에 설정했다면 비워두세요.")
    api_key = get_api_key(sidebar_key)

    if ai_on and anthropic is None:
        st.error("`pip install anthropic`을 먼저 실행하세요.")
    elif ai_on and not api_key:
        st.warning("API 키가 없습니다.")
    ai_ready = ai_on and anthropic is not None and bool(api_key)

    st.divider()
    if st.button("🔄 새로고침"):
        st.cache_data.clear()
        for k in [k for k in st.session_state if k.startswith("sum_")]:
            del st.session_state[k]
    st.caption("출처: Google News RSS · 뉴스 10분 / 요약 30분 캐시")

# ─────────────────────────────────────────────
# 메인 화면
# ─────────────────────────────────────────────
st.title("🌏 글로벌 정치·경제·국방 뉴스")
st.caption(f"마지막 조회: {datetime.now(KST).strftime('%Y-%m-%d %H:%M')} (KST)")

tabs = st.tabs(list(COUNTRIES.keys()))

for ti, (tab, (country, cfg)) in enumerate(zip(tabs, COUNTRIES.items())):
    with tab:
        use_local = source_mode == "현지 언론" and cfg["local"] is not None
        if source_mode == "현지 언론" and cfg["local"] is None:
            st.info("한국은 한국어 기사가 곧 현지 언론 기사입니다.")

        # 1) 분야별 기사 먼저 수집
        all_news = {}
        for cat in CATEGORIES:
            if use_local:
                query, lang = cfg["local"][cat], cfg["local"]["lang"]
            else:
                query, lang = cfg["ko"][cat], ("ko", "KR", "KR:ko")
            if keyword:
                query = f"{query} {keyword}"
            with st.spinner(f"{cat} 기사 불러오는 중..."):
                all_news[cat] = fetch_news(build_url(query, days, lang), limit)

        # 2) 국가 종합 브리핑
        if ai_ready:
            brief_key = f"sum_brief_{ti}"
            with st.container(border=True):
                c1, c2 = st.columns([4, 1])
                c1.markdown(f"#### 🌐 {country} AI 종합 브리핑")
                if c2.button("브리핑 생성", key=f"btn_brief_{ti}", use_container_width=True):
                    combined = "\n\n".join(
                        f"[{cat}]\n{headlines_text(all_news[cat])}"
                        for cat in CATEGORIES if all_news[cat]
                    )
                    if combined:
                        run_summary(brief_key, briefing_task(country), combined, api_key, model)
                if brief_key in st.session_state:
                    st.markdown(st.session_state[brief_key])
                else:
                    st.caption("버튼을 누르면 3개 분야를 종합한 브리핑을 생성합니다.")

        # 3) 분야별 3단 칼럼
        cols = st.columns(3)
        for ci, (col, cat) in enumerate(zip(cols, CATEGORIES)):
            with col:
                st.subheader(cat)
                news = all_news[cat]
                if not news:
                    st.write("기사가 없습니다.")
                    continue

                if ai_ready:
                    sum_key = f"sum_{ti}_{ci}"
                    if st.button("🤖 AI 요약", key=f"btn_{ti}_{ci}", use_container_width=True):
                        run_summary(sum_key, category_task(country, cat),
                                    headlines_text(news), api_key, model)
                    if sum_key in st.session_state:
                        st.info(st.session_state[sum_key])

                for n in news:
                    st.markdown(
                        f"**[{n['title']}]({n['link']})**  \n"
                        f"<span style='color:gray;font-size:0.85em'>"
                        f"{n['source']} · {time_ago(n['published'])}</span>",
                        unsafe_allow_html=True,
                    )
                    st.divider()
