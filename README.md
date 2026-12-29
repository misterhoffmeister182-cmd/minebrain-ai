# minebrain-ai
A system to help mining companies and gasoline companies to save money and be a more valuable 
import streamlit as st

st.set_page_config(page_title="MineBrain AI", page_icon="⛏️")
st.title("⛏️ MineBrain AI")
st.caption("Mining & Gasoline Intelligence - by AURION")

col1, col2 = st.columns(2)
col1.metric("🥇 GOLD", "$2,684 /oz", "+1.24%")
col2.metric("🥈 SILVER", "$31.42 /oz", "+2.87%")

st.divider()
st.header("1. Grade Prediction")
quartz = st.slider("Quartz % in rock", 0, 100, 65)
depth = st.slider("Depth (meters)", 0, 2000, 950)
color = st.slider("Rock color score", 1, 10, 7)

grade = (quartz * 0.08) + (color * 0.3)
if depth > 800:
    grade *= 1.2

if grade >= 5:
    st.success(f"HIGH GRADE: Gold {grade:.1f} g/t - Stuur plant toe")
elif grade >= 2:
    st.warning(f"MEDIUM GRADE: Gold {grade:.1f} g/t - Hou eenkant")
else:
    st.error(f"WASTE: Gold {grade:.1f} g/t - Moenie plant toe stuur nie")

st.divider()
st.header("2. Truck Failure Prediction")
truck = st.selectbox("Select Truck", ["HT-01", "HT-03", "HT-07", "HT-12"])
vibration = st.slider("Vibration", 0.0, 10.0, 8.2)
temp = st.slider("Engine Temp °C", 60, 120, 102)
hours = st.slider("Hours since service", 0, 1000, 620)

risk = 0
if vibration > 7.5: risk += 40
elif vibration > 5: risk += 20
if temp > 95: risk += 35
elif temp > 85: risk += 15
if hours > 500: risk += 25
elif hours > 300: risk += 10

st.progress(risk / 100)
if risk >= 70:
    st.error(f"🔴 {truck}: STOP - {risk}% kans hy breek binne 48 uur")
elif risk >= 40:
    st.warning(f"🟡 {truck}: WARNING - {risk}% risk, book service")
else:
    st.success(f"🟢 {truck}: SAFE - {risk}% risk")

st.divider()
st.header("3. Fleet Status")
for name, r in [("HT-01", 8), ("HT-03", 32), ("HT-07", 78), ("HT-12", 15)]:
    icon = "🔴" if r >= 70 else "🟡" if r >= 40 else "🟢"
    st.write(f"{icon} **{name}** - Failure risk: {r}%")
