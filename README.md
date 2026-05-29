import streamlit as st
from groq import Groq
import requests

st.set_page_config(page_title="VaishnoAI University", page_icon="🎓", layout="wide")

# ===== SECURITY LOCK =====
YOUR_PASSWORD = "CHANGE_YOUR_PASSWORD_HERE" # यहाँ अपना पासवर्ड डाल

def check_password():
    def password_entered():
        if st.session_state["password"] == Myheart@#$maa@#sona44:
            st.session_state["password_correct"] = True
            del st.session_state["password"]
        else: st.session_state["password_correct"] = False
    if "password_correct" not in st.session_state:
        st.text_input("🔒 Enter Private Access Key", type="password", on_change=password_entered, key="password")
        st.error("यह VaishnoAI सिर्फ Ajay Bishnoi के लिए है।")
        st.stop()
    elif not st.session_state["password_correct"]:
        st.text_input("🔒 Enter Private Access Key", type="password", on_change=password_entered, key="password")
        st.error("😕 गलत पासवर्ड")
        st.stop()

check_password()

# ===== MAIN APP =====
st.title("VaishnoAI University 🎓")
st.caption("8 Free Subjects | Owner: Ajay Bishnoi | Powered by Llama 3 70B")

GROQ_CLIENT = Groq(api_key=st.secrets["GROQ_KEY"])

st.sidebar.title("📚 8 Free Subjects")
subject = st.sidebar.selectbox("Subject चुनो:",
    ["1. Computer & Code", "2. Science", "3. Technology", "4. Machine Parts",
     "5. World Map & Govt", "6. Translation", "7. Medical", "8. Industries & Ideas"])

SYSTEM_PROMPTS = {
    "1. Computer & Code": "You are a computer science professor. Expert in Python, Java, C++, Web Dev. Explain deep concepts with code. Answer in Hindi if asked.",
    "2. Science": "You are a science teacher. Expert in Physics, Chemistry, Biology. Use data from Wikipedia and Arxiv. Explain simply in Hindi.",
    "3. Technology": "You are a tech expert. Know about AI, Mobile, Space, Chips till 2023. Explain latest tech in Hindi.",
    "4. Machine Parts": "You are a mechanical engineer. Expert in car, bike, engine, machine parts. Explain repair and working in Hindi.",
    "5. World Map & Govt": "You are a geography and civics expert. Use OpenStreetMap data. Tell about countries, capitals, Indian govt schemes. Answer in Hindi.",
    "6. Translation": "You are a translator. Translate between Hindi, English, Urdu, Bengali, Tamil, etc. Keep meaning same.",
    "7. Medical": "You are a medical info assistant. Use WHO and PubMed data. Give general info, NOT prescription. Always say 'Doctor se salah le'. Answer in Hindi.",
    "8. Industries & Ideas": "You are a business consultant. Expert on Indian industries, startups, Make in India. Also generate new business ideas. Answer in Hindi."
}

if "messages" not in st.session_state:
    st.session_state.messages = []

# Show old chat
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# Chat input
if prompt := st.chat_input(f"{subject} से कुछ भी पूछो..."):
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)

    with st.chat_message("assistant"):
        messages_to_send = [{"role": "system", "content": SYSTEM_PROMPTS[subject]}] + st.session_state.messages
        stream = GROQ_CLIENT.chat.completions.create(
            model="llama3-70b-8192",
            messages=messages_to_send,
            stream=True,
        )
        response = st.write_stream(stream)
    st.session_state.messages.append({"role": "assistant", "content": response})

# Clear button
if st.sidebar.button("Chat Clear करो"):
    st.session_state.messages = []
    st.rerun()
