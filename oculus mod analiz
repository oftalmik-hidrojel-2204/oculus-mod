import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import streamlit as st

st.set_page_config(page_title="OCULUS-MOD | Hidrojel Analiz", layout="wide")


def render_ana_sayfa() -> None:
    st.subheader("Uygulamanın amacı")
    st.write(
        "İnsan gözünün biyometrik ölçümleri ile hidrojel materyallerinin "
        "literatürden derlenen fiziksel, mekanik ve optik özelliklerini teorik "
        "modeller üzerinden karşılaştırmak."
    )
    c1, c2, c3 = st.columns(3)
    c1.metric("Biyometrik girdi", "6 değişken")
    c2.metric("Hesaplama modülü", "4 modül")
    c3.metric("Çıktı türü", "Teorik analiz")


def render_goz_biyometrisi() -> None:
    st.subheader("Göz biyometrik verileri")
    st.caption("Varsayılan değerler örnektir; klinik ölçüm değildir.")

    col1, col2 = st.columns(2)
    with col1:
        aksiyel = st.number_input("Aksiyel uzunluk (mm)", 18.0, 32.0, 24.80, 0.10)
        goz_acikligi = st.number_input("Göz açıklığı yarıçapı (mm)", 4.0, 12.0, 7.80, 0.10)
        lens_capi = st.number_input("Kristalin lens çapı (mm)", 6.0, 12.0, 9.00, 0.10)
    with col2:
        yatay_cap = st.number_input("Yatay göz çapı (mm)", 18.0, 30.0, 23.50, 0.10)
        gib = st.number_input("Göz içi basıncı (mmHg)", 5.0, 40.0, 15.00, 0.50)
        lens_egri = st.number_input("Lens eğrilik yarıçapı (mm)", 5.0, 16.0, 10.00, 0.10)

    st.session_state["d_lens"] = lens_capi

    oranlar = pd.DataFrame(
        [
            ("Aksiyel uzunluk / yatay çap", round(aksiyel / yatay_cap, 4)),
            ("Göz açıklığı yarıçapı / yatay çap", round(goz_acikligi / yatay_cap, 4)),
            ("Lens çapı / yatay çap", round(lens_capi / yatay_cap, 4)),
            ("Lens eğrilik yarıçapı / lens çapı", round(lens_egri / lens_capi, 4)),
        ],
        columns=["Oran", "Hesaplanan değer"],
    )
    st.dataframe(oranlar, use_container_width=True, hide_index=True)
    st.caption(f"Referans GİB: {gib:.1f} mmHg. Klinik risk veya hacim üretmez.")


def render_hidrojel_kartlari() -> None:
    st.subheader("Hidrojel bileşenleri (literatür referansları)")
    df = pd.DataFrame(
        [
            ("P407", 15.0, "%", "Termoduyarlı matris referansı"),
            ("P407", 20.5, "%", "Yüksek konsantrasyon karşılaştırması"),
            ("P188", 5.0, "%", "Faz geçiş sıcaklığı dengeleyici"),
            ("HPMC", 2.5, "%", "Viskozite düzenleyici"),
            ("Sodyum Hiyalüronat", 0.3, "%", "Biyouyumlu polimer referansı"),
            ("Trehaloz", 3.0, "%", "Ozmoprotektan referansı"),
        ],
        columns=["Bileşen", "Değer", "Birim", "Not"],
    )
    st.dataframe(df, use_container_width=True, hide_index=True)


def render_mekanik_modeller() -> None:
    st.subheader("Tek eksenli Neo-Hookean modeli")
    st.latex(r"\sigma = G \left(\lambda - \lambda^{-2}\right)")

    g_kpa = st.number_input("Kayma modülü G (kPa)", 0.5, 50.0, 5.0, 0.5)
    lam = st.slider("Uzama oranı λ", 1.00, 2.00, 1.20, 0.01)
    sigma = g_kpa * (lam - lam**-2)
    st.metric("Model gerilmesi", f"{sigma:.3f} kPa")

    lam_grid = np.linspace(1.0, 2.0, 80)
    fig, ax = plt.subplots(figsize=(6.4, 3.6))
    ax.plot(lam_grid, g_kpa * (lam_grid - lam_grid**-2), linewidth=2.2)
    ax.scatter([lam], [sigma], zorder=5)
    ax.set_xlabel("Uzama oranı λ")
    ax.set_ylabel("Nominal gerilme (kPa)")
    ax.grid(alpha=0.3)
    st.pyplot(fig)
    plt.close(fig)


def render_optik_analiz() -> None:
    st.subheader("Snell kırılma hesabı")
    st.latex(r"n_1 \sin(\theta_1) = n_2 \sin(\theta_2)")

    n1 = st.number_input("Birinci ortam n1", 1.000, 1.700, 1.336, 0.001, format="%.3f")
    n2 = st.number_input("İkinci ortam n2", 1.000, 1.700, 1.400, 0.001, format="%.3f")
    theta1 = st.slider("Geliş açısı θ1 (°)", 0.0, 85.0, 30.0, 0.5)

    sin_t2 = (n1 / n2) * np.sin(np.deg2rad(theta1))
    if abs(sin_t2) > 1.0:
        st.warning("Tam iç yansıma oluştu.")
        return

    theta2 = float(np.rad2deg(np.arcsin(sin_t2)))
    st.metric("Kırılma açısı θ2", f"{theta2:.2f}°")


def render_parametrik_hacim() -> None:
    st.subheader("Parametrik hacim duyarlılığı")
    st.caption("Boyutsuz oran üretir; klinik enjeksiyon hacmi veya doz vermez.")

    col1, col2 = st.columns(2)
    with col1:
        d_lens = st.number_input(
            "Kristalin lens çapı (mm)",
            min_value=6.0,
            max_value=12.0,
            value=float(st.session_state.get("d_lens", 9.0)),
            step=0.1,
        )
        w = st.slider("Halka kalınlığı w (mm)", 0.2, 2.0, 0.8, 0.1)
        h = st.slider("Bant yüksekliği h (mm)", 0.5, 4.0, 2.0, 0.1)
    with col2:
        k = st.slider("Geometrik katsayı k", 0.20, 1.00, 0.65, 0.05)
        phi = st.slider("Boyutsuz dolum oranı φ", 0.10, 1.00, 0.60, 0.05)
        q_v = st.slider("Şişme oranı Q_V (V_denge / V_0)", 1.00, 2.50, 1.25, 0.05)

    r1 = d_lens / 2.0
    r2 = r1 + w
    v_ref = np.pi * (r2*2 - r1*2) * h
    if v_ref <= 0:
        st.error("Referans geometri geçersiz.")
        return

    model_orani = phi * k
    baslangic_orani = model_orani / q_v

    m1, m2 = st.columns(2)
    m1.metric("V_model / V_ref", f"{model_orani:.3f}")
    m2.metric("V_0 / V_ref (şişme öncesi)", f"{baslangic_orani:.3f}")

    q_grid = np.linspace(1.0, 2.5, 60)
    fig, ax = plt.subplots(figsize=(6.4, 3.6))
    ax.plot(q_grid, (phi * k) / q_grid, linewidth=2.2, label="V_0 / V_ref")
    ax.axhline(model_orani, linestyle="--", linewidth=1.4, label="V_model / V_ref")
    ax.scatter([q_v], [baslangic_orani], zorder=5)
    ax.set_xlabel("Hacimsel şişme oranı Q_V")
    ax.set_ylabel("Boyutsuz hacim oranı")
    ax.set_ylim(0, 1.05)
    ax.grid(alpha=0.3)
    ax.legend()
    st.pyplot(fig)
    plt.close(fig)


def render_sinirliliklar() -> None:
    st.subheader("Bilimsel ve klinik sınırlılıklar")
    st.markdown(
        """
- Tıbbi cihaz, klinik doğrulama veya tedavi öneri aracı değildir.
- Enjeksiyon hacmi, klinik doz veya uygulama tekniği üretmez.
- Tek eksenli Neo-Hookean ve Snell yasası gerçek dokuyu tam temsil etmez.
- Biyouyumluluk, şişme ve kararlılık yalnızca laboratuvar deneyleriyle sınanır.
"""
    )


st.title("OCULUS-MOD | Hidrojel Hesaplama Motoru")
st.warning(
    "Teorik araştırma aracıdır. Klinik enjeksiyon hacmi, güvenli miktar veya doz hesaplamaz."
)

SAYFALAR = {
    "Ana Sayfa": render_ana_sayfa,
    "Göz biyometrisi": render_goz_biyometrisi,
    "Hidrojel veri kartları": render_hidrojel_kartlari,
    "Mekanik modeller": render_mekanik_modeller,
    "Optik analiz": render_optik_analiz,
    "Parametrik hacim duyarlılığı": render_parametrik_hacim,
    "Sınırlılıklar": render_sinirliliklar,
}

modul = st.sidebar.radio("Modül seçin", list(SAYFALAR.keys()))
SAYFALAR[modul]()
