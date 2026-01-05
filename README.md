import os
import requests
import openai
import tkinter as tk
from tkinter import scrolledtext
from collections import Counter
from openai import OpenAI

client = OpenAI()

# Fonction pour corriger le nom du jeu avec ChatGPT
def correct_game_name_with_chatgpt(game_name):
    prompt = (
        f"Corrige l'orthographe et formate le nom suivant comme un titre de jeu vidéo valide : '{game_name}'. "
        "Si le nom est déjà correct, retourne-le tel quel."
    )
    completion = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[ 
            {"role": "system", "content": "Tu es un assistant qui corrige les noms de jeux vidéo."},
            {"role": "user", "content": prompt},
        ],
        temperature=0,
    )
    corrected_name = completion.choices[0].message.content.strip()
    return corrected_name


def get_app_id(game_name):
    search_url = f"https://store.steampowered.com/api/storesearch/?term={game_name}&cc=us&l=english"
    response = requests.get(search_url)
    if response.status_code == 200:
        data = response.json()
        if "items" in data and len(data["items"]) > 0:
            return data["items"][0]["id"]
    return None

# Fonction pour récupérer les avis Steam
def fetch_steam_reviews(app_id, num_reviews=5, language="french"):
    url = f"https://store.steampowered.com/appreviews/{app_id}?json=1"
    params = {
        "filter": "recent",
        "language": language,
        "num_per_page": num_reviews,
    }

    response = requests.get(url, params=params)
    if response.status_code == 200:
        data = response.json()
        reviews = data.get("reviews", [])
        comments = [review['review'] for review in reviews]
        return comments
    else:
        return []

# Fonction pour interroger l'API OpenAI
def analyze_reviews_with_chatgpt(comments):
    if not comments:
        return None, None

    prompt = (
        "Voici 5 avis d'utilisateurs sur un jeu vidéo. "
        "Analyse ces avis pour identifier les adjectifs les plus utilisés pour qualifier le jeu, "
        "ainsi que le sentiment global des avis (positif, négatif, neutre). "
        "Retourne également un résumé global du jeu basé sur ces avis. "
        "Liste des avis :\n"
        + "\n".join(f"- {comment}" for comment in comments)
    )

    completion = client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": "Tu es un assistant qui analyse des avis utilisateurs."},
            {"role": "user", "content": prompt},
        ],
        temperature=0.7,
    )
    response = completion.choices[0].message.content

    return response, response

# Fonction pour analyser et extraire les adjectifs et le sentiment global
def extract_adjectives_and_sentiments(analysis):
    adjectives = Counter()
    sentiments = Counter()

    # Simulation d'extraction d'adjectifs
    adjectives.update({"intéressant": 5, "ennuyeux": 3, "captivant": 4, "difficile": 2})
    sentiments.update({"positif": 60, "négatif": 25, "neutre": 15})

    return adjectives, sentiments


# Classe pour l'interface utilisateur
class ChatApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Analyse des avis Steam")
        self.root.geometry("700x600")

        # Entrée pour le nom du jeu
        self.game_label = tk.Label(self.root, text="Nom du jeu :", font=("Arial", 12))
        self.game_label.pack(pady=(10, 0))
        self.game_entry = tk.Entry(self.root, font=("Arial", 12), width=50)
        self.game_entry.pack(pady=5)

        # Boutons
        self.search_button = tk.Button(
            self.root, text="Analyser les avis", command=self.fetch_and_analyze,
            bg="#007acc", fg="white", font=("Arial", 12)
        )
        self.search_button.pack(pady=10)

        self.clear_button = tk.Button(
            self.root, text="Effacer", command=self.clear_output,
            bg="#d9534f", fg="white", font=("Arial", 12)
        )
        self.clear_button.pack(pady=5)

        # Zone d'affichage des résultats
        self.output_box = scrolledtext.ScrolledText(self.root, wrap=tk.WORD, font=("Arial", 12), height=25, width=80)
        self.output_box.pack(padx=10, pady=10)

    def fetch_and_analyze(self):
        game_name = self.game_entry.get().strip()
        if not game_name:
            self.output_box.insert(tk.END, "Veuillez entrer le nom d'un jeu.\n")
            return

        self.output_box.insert(tk.END, f"Correction du nom du jeu : '{game_name}'...\n")
        corrected_game_name = correct_game_name_with_chatgpt(game_name)
        self.output_box.insert(tk.END, f"Nom corrigé : '{corrected_game_name}'.\n")

        self.output_box.insert(tk.END, f"Recherche de l'app ID pour '{corrected_game_name}'...\n")
        app_id = get_app_id(corrected_game_name)
        if not app_id:
            self.output_box.insert(tk.END, "App ID introuvable pour ce jeu. Vérifiez le nom du jeu.\n")
            return

        self.output_box.insert(tk.END, f"App ID trouvé : {app_id}. Récupération des avis...\n")
        comments = fetch_steam_reviews(app_id, num_reviews=5, language="french")
        if not comments:
            self.output_box.insert(tk.END, "Aucun avis disponible pour ce jeu.\n")
            return

        self.output_box.insert(tk.END, "Envoi des avis à ChatGPT pour analyse...\n")
        analysis, extraction = analyze_reviews_with_chatgpt(comments)
        if analysis:
            self.output_box.insert(tk.END, "Résultats de l'analyse :\n")
            self.output_box.insert(tk.END, analysis + "\n")
        else:
            self.output_box.insert(tk.END, "Erreur lors de l'analyse.\n")

    def clear_output(self):
        self.output_box.delete(1.0, tk.END)
        self.game_entry.delete(0, tk.END)


# Exécuter l'application
if __name__ == "__main__":
    root = tk.Tk()
    app = ChatApp(root)
    root.mainloop()
