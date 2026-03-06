# pronostic-app
import streamlit as st
import google.generativeai as genai
from PIL import Image
import json
import re

# --- CONFIGURATION ---
# Remplace par ta nouvelle clé API sécurisée
genai.configure(api_key="AIzaSyDMLhaOiJMEYdyjLGXG2u5G9Ko2xSg-xyc")
model = genai.GenerativeModel('gemini-1.5-flash') # Modèle rapide et gratuit

st.set_page_config(page_title="Football AI Predictor", layout="centered")
st.title("⚽ Pronostics Automatiques par IA")

# --- INTERFACE ---
uploaded_file = st.file_uploader("1. Téléchargez l'image de l'historique", type=["jpg", "jpeg", "png"])
matchs_entree = st.text_area("2. Entrez les matchs à prédire (ex: Real vs Barca)")

if st.button("Générer les Pronostics"):
    if uploaded_file and matchs_entree:
        with st.spinner('L\'IA analyse l\'image et calcule les probabilités...'):
            try:
                img = Image.open(uploaded_file)
                
                # Le Prompt configuré pour renvoyer du JSON
                prompt = f"""
                Analyse l'historique dans cette image. 
                Utilise ces données pour prédire ces matchs : {matchs_entree}.
                Réponds UNIQUEMENT sous forme de JSON structuré comme cet exemple :
                [
                  {{"Match": "Equipe A vs Equipe B", "Score": "2-1", "Probabilite": "65%", "Conseil": "Victoire à domicile"}},
                  {{"Match": "Equipe C vs Equipe D", "Score": "1-1", "Probabilite": "40%", "Conseil": "Match nul"}}
                ]
                """
                
                response = model.generate_content([prompt, img])
                
                # Extraction du JSON dans la réponse (nettoyage des balises ```json)
                json_match = re.search(r'\[.*\]', response.text, re.DOTALL)
                
                if json_match:
                    data = json.loads(json_match.group())
                    # 3. AFFICHAGE DANS UN JOLI TABLEAU
                    st.success("Analyse terminée !")
                    st.table(data) 
                else:
                    st.error("L'IA n'a pas renvoyé un format de données valide.")
                    st.write(response.text)
                    
            except Exception as e:
                st.error(f"Erreur : {e}")
    else:
        st.warning("Veuillez remplir tous les champs.")
        
