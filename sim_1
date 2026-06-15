import streamlit as st

st.title("Wie viele Menschen stehen im Stau?")

stau = st.slider("Staulänge (km)", 1, 300, 1)
spuren = st.slider("Anzahl Spuren", 1, 5, 1)
abstand = st.slider("Abstand pro Fahrzeug (m)", 0.5, 5.0, 0.5)
geschwindigkeit= st.slider("HöchstGeschwindigkeit (km/h)", 100, 200, 100)
groesse = st.slider("Länge des Fahrzeugs (m)", 3.0, 8.0, 3.0)
personen = st.slider("Personen pro Fahrzeug", 1.0, 4.0, 1.0)
jahreszeit= st.select_slider("Jahreszeit", options=["Frühling", "Sommer", "Herbst", "Winter"])

fahrzeuge = stau * 1000 * spuren / (abstand+groesse)
menschen = fahrzeuge * personen
st.metric("Menschen im Stau", f"{menschen:,.0f}")
