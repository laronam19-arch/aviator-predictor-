# aviator-predictor-
import streamlit as st
import pandas as pd
import statistics

st.set_page_config(
    page_title="AVIATOR ANALYZER PRO",
    page_icon="✈️",
    layout="centered"
)

st.title("✈️ AVIATOR ANALYZER PRO")
st.caption("Mfumo wa kuchambua historia ya multiplier")

if "historia" not in st.session_state:
    st.session_state.historia = []

st.subheader("📥 Ingiza matokeo")

ingizo = st.text_area(
    "Andika multiplier zako, ukitenganisha kwa koma",
    placeholder="2.04, 1.51, 2.53, 10.80"
)

if st.button("➕ Hifadhi matokeo", use_container_width=True):
    try:
        thamani = [
            float(x.strip().lower().replace("x", ""))
            for x in ingizo.split(",") if x.strip()
        ]

        if not thamani or any(x <= 0 for x in thamani):
            st.error("Ingiza multiplier zilizo kubwa kuliko sifuri.")
        else:
            st.session_state.historia.extend(thamani)
            st.session_state.historia = (
                st.session_state.historia[-100:]
            )
            st.success("Matokeo yamehifadhiwa!")

    except ValueError:
        st.error("Tumia namba sahihi zilizotenganishwa kwa koma.")

historia = st.session_state.historia

if historia:
    data = pd.DataFrame({
        "Namba ya raundi": range(1, len(historia) + 1),
        "Multiplier": historia
    })

    st.subheader("📊 Takwimu za matokeo")

    st.metric("Matokeo yaliyohifadhiwa", len(historia))
    st.metric("Wastani (Mean)", f"{statistics.mean(historia):.2f}x")
    st.metric("Median", f"{statistics.median(historia):.2f}x")
    st.metric(
        "Matokeo zaidi ya 2x",
        f"{sum(x > 2 for x in historia)} / {len(historia)}"
    )

    st.subheader("📈 Grafu ya matokeo")
    st.line_chart(data.set_index("Namba ya raundi")["Multiplier"])

    st.subheader("📋 Historia ya matokeo")
    st.dataframe(data.iloc[::-1], use_container_width=True)

    csv = data.to_csv(index=False).encode("utf-8")

    st.download_button(
        "⬇️ Pakua historia",
        csv,
        file_name="historia_aviator.csv",
        mime="text/csv",
        use_container_width=True
    )

    faili = st.file_uploader(
        "Rejesha historia ya zamani (CSV)",
        type=["csv"]
    )

    if faili is not None:
        try:
            zamani = pd.read_csv(faili)
            thamani = zamani["Multiplier"].astype(float).tolist()

            if not thamani or any(x <= 0 for x in thamani):
                st.error("Faili lina data isiyofaa.")
            else:
                st.session_state.historia = thamani[-100:]
                st.success("Historia imerejeshwa!")
        except Exception:
            st.error("Faili hili halina muundo sahihi.")

    if st.button("🗑️ Futa historia yote"):
        st.session_state.historia = []
        st.rerun()

else:
    st.info("Bado hakuna matokeo. Ingiza multiplier zako hapo juu.")

st.divider()
st.caption(
    "Tahadhari: Uchambuzi huu unaelezea historia pekee. "
    "Hautabiri wala kuhakikisha multiplier ya raundi inayofuata."
)
