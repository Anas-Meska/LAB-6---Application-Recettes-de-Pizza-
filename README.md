# LAB-6---Application-Recettes-de-Pizza-
Création du modèle Produit
Chaque pizza sera représentée par un objet Produit comportant un identifiant, un nom, un prix, une durée, une image et des descriptions.
Code : classes/Produit.java
package com.example.pizzarecipes.classes;

public class Produit {
    private static long AUTO_ID = 1; // auto-incrément en mémoire

    private long id;
    private String nom;
    private double prix;
    private int imageRes;
    private String duree;
    private String ingredients;
    private String description;
    private String etapes;

    // Constructeur sans paramètres
    public Produit() {
        this.id = AUTO_ID++;
    }

    // Constructeur complet
    public Produit(String nom, double prix, int imageRes, String duree,
                   String ingredients, String description, String etapes) {
        this.id = AUTO_ID++;
        this.nom = nom;
        this.prix = prix;
        this.imageRes = imageRes;
        this.duree = duree;
        this.ingredients = ingredients;
        this.description = description;
        this.etapes = etapes;
    }

    // Getters et Setters
    public long getId() { return id; }
    public String getNom() { return nom; }
    public void setNom(String nom) { this.nom = nom; }
    public double getPrix() { return prix; }
    public void setPrix(double prix) { this.prix = prix; }
    public int getImageRes() { return imageRes; }
    public void setImageRes(int imageRes) { this.imageRes = imageRes; }
    public String getDuree() { return duree; }
    public void setDuree(String duree) { this.duree = duree; }
    public String getIngredients() { return ingredients; }
    public void setIngredients(String ingredients) { this.ingredients = ingredients; }
    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }
    public String getEtapes() { return etapes; }
    public void setEtapes(String etapes) { this.etapes = etapes; }

    @Override
    public String toString() {
        return nom + " - " + prix + " €";
    }
}
💡 Explication :
La variable AUTO_ID permet de générer automatiquement des identifiants uniques.
Le constructeur complet initialise tous les champs.
La méthode toString() est utile pour le débogage et l’affichage.
