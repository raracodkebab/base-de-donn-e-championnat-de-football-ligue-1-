# base-de-donnee-championnat-de-football-ligue-1-  
Objectif : gérer les équipes, joueurs, matches, saisons, stades, personnel technique, transferts, arbitres et classements   
<img width="541" height="1273" alt="image" src="https://github.com/user-attachments/assets/43e79568-a0b7-4b65-9302-1b0988b5eda7" />  
<img width="545" height="423" alt="image" src="https://github.com/user-attachments/assets/b73d1e6a-5f33-491b-92bd-16bfdf864f7f" />  
## Modèle E/A (Entité / Association) — description des associations et cardinalités
Puis avec mes entités, association et cardinalité j'ai concevoir mon MCD.  
Ici le dessin à été réaliser sur logiciel de conception graphique     
<img width="678" height="628" alt="image" src="https://github.com/user-attachments/assets/778fc412-6d48-404e-9635-eb1683c876fd" />    
## Le passage entre le modele Mcd et Mld (les regles)  
A partir du Mcd et des règles de passages j'ai réaliser mon MLD  
<img width="797" height="789" alt="image" src="https://github.com/user-attachments/assets/5d5a1ddd-0fdf-4fa4-937d-9817b0bf1cbe" />  
## Création de la base donnée et de son alimentation   
Après cela il fallu crée la base de donnée bien sûr à l'aide de mes connaissance j'ai pu crée cette base de donnée sur Mysql et j'ai l'ai avec les données officiel de chaque joueur des effectifs de ligue 1.  
petit extrait pour la création d'une table :  
-- Table `mydb`.`Joueur_D_Equipe`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`Joueur_D_Equipe` (
  `Joueur_idJoueur` INT NOT NULL,
  `Equipe_idEquipe` INT NOT NULL,
  PRIMARY KEY (`Joueur_idJoueur`, `Equipe_idEquipe`),
  INDEX `fk_Joueur_has_Equipe_Equipe1_idx` (`Equipe_idEquipe` ASC) ,
  INDEX `fk_Joueur_has_Equipe_Joueur1_idx` (`Joueur_idJoueur` ASC) ,
  CONSTRAINT `fk_Joueur_has_Equipe_Joueur1`
    FOREIGN KEY (`Joueur_idJoueur`)
    REFERENCES `mydb`.`Joueur` (`idJoueur`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_Joueur_has_Equipe_Equipe1`
    FOREIGN KEY (`Equipe_idEquipe`)
    REFERENCES `mydb`.`Equipe` (`idEquipe`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;
petit extrait de l'allimentation:  
-- toulouse 
INSERT INTO Joueur (
Nom,Prenom,Date_de_naissance,Nationalite,Poste,Taille_m,Poids_Kg,Pieds_fort,age,buts_total,Passe_decisive_total,Note_total,Cartons_jaunes,Cartons_rouges,Matchs_joues)VALUES
-- Gardiens

('Mchindra', 'Said', '2005-01-01', 'France', 'Gardien', 1.85, 75, 'Droitier', 20, 0, 0, 6.0, 0, 0, 6),
('Niflore', 'Mathys Sauveur', '2007-01-01', 'France', 'Gardien', 1.88, 75, 'Droitier', 18, 0, 0, 6.0, 0, 0, 3),
('Lacombe', 'Justin', '2003-01-01', 'France', 'Gardien', 1.92, 75, 'Droitier', 22, 0, 0, 6.0, 0, 0, 3),
('Restes', 'Guillaume', '2005-01-01', 'France', 'Gardien', 1.88, 82, 'Gaucher', 20, 1, 0, 6.5, 0, 0, 22),
-- Défenseurs

('Rogel', 'Agustín', '1998-01-01', 'Uruguay/Italie', 'Défenseur', 1.90, 84, 'Droitier', 26, 0, 0, 6.2, 0, 0, 4),
('Nicolaisen', 'Rasmus', '1997-01-01', 'Danemark', 'Défenseur', 1.91, 81, 'Gaucher', 27, 3, 0, 6.4, 0, 0, 34),
('McKenzie', 'Mark', '1999-01-01', 'USA/Jamaïque', 'Défenseur', 1.83, 84, 'Droitier', 25, 0, 0, 6.3, 0, 0, 32),
('Cresswell', 'Charlie', '2003-01-01', 'Angleterre', 'Défenseur', 1.90, 73, 'Droitier', 22, 0, 0, 6.1, 0, 0, 31),
('Akdağ', 'Ümit', '2004-01-01', 'Roumanie/Turquie', 'Défenseur', 1.92, 75, 'Gaucher', 21, 0, 0, 6.0, 0, 0, 6),
('Kamanzi', 'Warren', '2000-01-01', 'Norvège/Rwanda', 'Défenseur', 1.77, 60, 'Droitier', 25, 1, 0, 6.3, 0, 0, 8),
('Suazo', 'Gabriel', '1998-01-01', 'Chili', 'Défenseur', 1.78, 69, 'Gaucher', 26, 0, 0, 6.4, 0, 0, 10),
('Sidibé', 'Djibril', '1993-01-01', 'France/Mali', 'Défenseur', 1.83, 71, 'Droitier', 31, 0, 0, 6.2, 0, 0, 12),
('Methalie', 'Dayann', '2006-01-01', 'France', 'Défenseur', 1.86, 70, 'Gaucher', 18, 0, 0, 6.0, 0, 0, 0),
('Aradj', 'Ilyes', '2006-01-01', 'France/Algérie', 'Défenseur', 1.79, 75, 'Gaucher', 18, 0, 0, 6.0, 0, 0, 0),
('Canvot', 'Jaydee', '2007-01-01', 'France', 'Défenseur', 1.80, 75, 'Droitier', 17, 0, 0, 6.0, 0, 0, 3),

-- Milieux

('Aboukhlal', 'Zakaria', '2000-02-18', 'Maroc', 'Milieu', 1.79, 73, 'Ambidextre', 25, 7, 53, 6.8, 4, 0, 26),
('Sierro', 'Vincent', '1995-10-08', 'Suisse', 'Milieu', 1.85, 76, 'Droitier', 29, 5, 19, 6.9, 4, 0, 30),
('Magri', 'Frank', '1999-09-04', 'France/Cameroun', 'Milieu', 1.78, 74, 'Droitier', 25, 5, 39, 6.7, 6, 1, 31),
('Schmidt', 'Niklas', '1998-03-01', 'Allemagne', 'Milieu', 1.84, 78, 'Ambidextre', 27, 0, 3, 6.5, 0, 0, 9),
('Zajc', 'Miha', '1994-07-01', 'Slovénie', 'Milieu', 1.78, 75, 'Droitier', 30, 0, 9, 6.6, 2, 0, 19),
('Cásseres', 'Cristian', '2000-01-20', 'Venezuela', 'Milieu', 1.76, 74, 'Droitier', 25, 1, 13, 6.7, 3, 0, 34),
('Zuliani', 'Edhy Yvan', '2004-08-11', 'Algérie', 'Milieu', 1.75, 72, 'Gaucher', 20, 0, 0, 6.3, 0, 0, 2),
('Saka', 'Mathis', '2006-09-20', 'France', 'Milieu', 1.72, 70, 'Droitier', 18, 0, 0, 6.2, 0, 0, 1),

-- Attaquants

('Azizi', 'Ilyas', '2008-04-13', 'France/Maroc', 'Attaquant', 1.73, 68, 'Droitier', 17, 0, 0, 6.0, 0, 0, 0),
('Gboho', 'Yann', '2001-01-14', 'France/Côte d\'Ivoire', 'Attaquant', 1.78, 75, 'Droitier', 24, 5, 51, 6.8, 2, 0, 31),
('King', 'Joshua', '1992-01-15', 'Norvège/Gambie', 'Attaquant', 1.80, 77, 'Droitier', 33, 6, 39, 6.9, 5, 0, 30),
('Dønnum', 'Aron', '1998-04-20', 'Norvège', 'Attaquant', 1.78, 74, 'Gaucher', 27, 2, 49, 6.7, 3, 0, 35),
('Messali', 'Rafik', '2003-04-28', 'Algérie/France', 'Attaquant', 1.77, 73, 'Droitier', 22, 0, 6, 6.5, 0, 0, 16),
('Edjouma', 'Noah', '2005-10-04', 'France/Cameroun', 'Attaquant', 1.82, 76, 'Droitier', 19, 2, 4, 6.4, 0, 0, 11),
('Babicka', 'Shavy', '2000-06-01', 'Gabon', 'Attaquant', 1.79, 75, 'Droitier', 25, 4, 16, 6.6, 1, 0, 33);  
  
Et par la suite j'ai pu crée un déclancheur qui dans mon cas se mets en place après qu'on a notre base de donnée 
petit extrait d'un des déclancheur : 
DELIMITER $$

CREATE TRIGGER update_matchs_joues
AFTER INSERT ON Participation
FOR EACH ROW
BEGIN
  UPDATE Joueur
  SET Matchs_joues = IFNULL(Matchs_joues, 0) + 1
  WHERE idJoueur = NEW.Joueur_idJoueur;
END$$

DELIMITER ;
