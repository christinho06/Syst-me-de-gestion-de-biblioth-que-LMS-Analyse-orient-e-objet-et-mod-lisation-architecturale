# Analyse Orientée Objet — Système de Gestion de Bibliothèque

---

## 1. Analyse des besoins

### 1.1 Acteurs du système

| Acteur | Rôle |
|---|---|
| **Bibliothécaire** | Gère les livres, les membres et supervise toutes les opérations |
| **Membre** | Emprunte et rend des livres, consulte le catalogue |
| **Système** | Envoie des notifications automatiques (retards, rappels) |

---

### 1.2 Cas d'utilisation principaux

| # | Cas d'utilisation | Acteur principal |
|---|---|---|
| UC1 | Rechercher un livre | Membre, Bibliothécaire |
| UC2 | Emprunter un livre | Membre |
| UC3 | Rendre un livre | Membre |
| UC4 | Ajouter un livre | Bibliothécaire |
| UC5 | Gérer les membres | Bibliothécaire |
| UC6 | Consulter les retards | Bibliothécaire, Système |
| UC7 | Recevoir une notification de retard | Membre |

---

### 1.3 Diagramme de cas d'utilisation

```mermaid
graph LR
    Membre((Membre))
    Bibliothecaire((Bibliothécaire))
    Systeme((Système))

    subgraph Système de Bibliothèque
        UC1[Rechercher un livre]
        UC2[Emprunter un livre]
        UC3[Rendre un livre]
        UC4[Ajouter / Supprimer un livre]
        UC5[Gérer les membres]
        UC6[Consulter les retards]
        UC7[Recevoir une notification]
    end

    Membre --> UC1
    Membre --> UC2
    Membre --> UC3
    Membre --> UC7

    Bibliothecaire --> UC1
    Bibliothecaire --> UC4
    Bibliothecaire --> UC5
    Bibliothecaire --> UC6

    Systeme --> UC7
    UC6 -.->|inclut| UC7
```

---

## 2. Architecture du système

### 2.1 Couches architecturales

Le système est divisé en **3 couches** selon le principe de séparation des responsabilités :

| Couche | Responsabilité | Composants |
|---|---|---|
| **Interface Utilisateur** | Interactions avec les acteurs | Console CLI / Interface Web |
| **Logique Métier** | Règles et traitements | LibrarySystem, BorrowService, NotificationService |
| **Accès aux Données** | Persistance et stockage | UserRepository, BookRepository, TransactionRepository |

### 2.2 Diagramme architectural de haut niveau

```mermaid
graph TD
    A([Bibliothécaire]) --> UI
    B([Membre]) --> UI

    subgraph Couche Interface Utilisateur
        UI[Interface Console / Web]
    end

    subgraph Couche Logique Métier
        LS[LibrarySystem Singleton]
        BS[BorrowService]
        NS[NotificationService Observer]
        UF[UserFactory Factory]
    end

    subgraph Couche Accès aux Données
        UR[(UserRepository)]
        BR[(BookRepository)]
        TR[(TransactionRepository)]
    end

    UI --> LS
    LS --> BS
    LS --> NS
    LS --> UF
    BS --> UR
    BS --> BR
    BS --> TR
    NS --> UR
```

---

## 3. Analyse Orientée Objet (AOO)

### 3.1 Diagramme de classes

```mermaid
classDiagram
    class User {
        <<abstract>>
        +int id
        +String name
        +String email
        +List~Book~ borrowedBooks
        +List observers
        +getMaxBooks()* int
        +getType()* String
        +addObserver(observer)
        +removeObserver(observer)
        +notify(message)
    }

    class Student {
        +String studentId
        +getMaxBooks() int
        +getType() String
    }

    class Teacher {
        +String department
        +getMaxBooks() int
        +getType() String
    }

    class Book {
        +int id
        +String title
        +String author
        +String isbn
        +Boolean available
        +isAvailable() Boolean
        +toString() String
    }

    class BorrowTransaction {
        +int id
        +User user
        +Book book
        +Date borrowDate
        +Date dueDate
        +Date returnDate
        +Boolean returned
        +isOverdue() Boolean
        +markReturned()
        +getStatus() String
        +toString() String
    }

    class LibrarySystem {
        <<Singleton>>
        -LibrarySystem _instance$
        +List~User~ users
        +List~Book~ books
        +List~BorrowTransaction~ transactions
        +getInstance()$ LibrarySystem
        +addUser(user)
        +addBook(title, author, isbn) Book
        +borrowBook(userId, bookId) BorrowTransaction
        +returnBook(transactionId)
        +checkOverdue()
        +listBooks()
        +listUsers()
        +listTransactions()
    }

    class UserFactory {
        <<Factory>>
        -int _idCounter$
        +createUser(type, name, email, extra)$ User
    }

    class NotificationService {
        <<Observer>>
        +String channel
        +List history
        +update(user, message)
        +printHistory()
    }

    User <|-- Student
    User <|-- Teacher
    LibrarySystem "1" --> "*" User : gère
    LibrarySystem "1" --> "*" Book : catalogue
    LibrarySystem "1" --> "*" BorrowTransaction : enregistre
    BorrowTransaction --> "1" User : concerne
    BorrowTransaction --> "1" Book : porte sur
    UserFactory ..> Student : crée
    UserFactory ..> Teacher : crée
    User o-- NotificationService : observe
```

---

### 3.2 Diagramme de séquence — UC2 : Emprunter un livre

```mermaid
sequenceDiagram
    actor Membre
    participant UI as Interface
    participant LS as LibrarySystem
    participant B as Book
    participant TX as BorrowTransaction

    Membre->>UI: borrowBook(userId, bookId)
    UI->>LS: borrowBook(userId, bookId)
    LS->>LS: findUser(userId)
    LS->>LS: findBook(bookId)
    LS->>B: isAvailable()
    B-->>LS: true

    alt Livre disponible ET limite non atteinte
        LS->>B: available = false
        LS->>TX: new BorrowTransaction(user, book, 14 jours)
        TX-->>LS: transaction créée
        LS-->>UI: transaction
        UI-->>Membre: ✅ Emprunt confirmé — retour avant le [dueDate]
    else Livre déjà emprunté
        LS-->>UI: ❌ Livre non disponible
        UI-->>Membre: Le livre est déjà emprunté
    else Limite de livres atteinte
        LS-->>UI: ❌ Limite atteinte
        UI-->>Membre: Vous avez atteint votre quota de livres
    end
```

---

### 3.3 Diagramme de séquence — UC3 : Rendre un livre

```mermaid
sequenceDiagram
    actor Membre
    participant UI as Interface
    participant LS as LibrarySystem
    participant TX as BorrowTransaction
    participant B as Book
    participant NS as NotificationService

    Membre->>UI: returnBook(transactionId)
    UI->>LS: returnBook(transactionId)
    LS->>TX: findTransaction(transactionId)
    TX-->>LS: transaction

    LS->>TX: isOverdue()
    TX-->>LS: résultat

    alt En retard
        LS->>Membre: notify("Livre en retard !")
        Membre->>NS: update(user, message)
        NS-->>Membre: 📬 Notification enregistrée
    end

    LS->>TX: markReturned()
    LS->>B: available = true
    LS-->>UI: ✅ Retour enregistré
    UI-->>Membre: Merci, retour bien pris en compte
```

---

### 3.4 Diagramme d'état — Objet Book

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Disponible : addBook()

    Disponible --> Emprunté : borrowBook()\n[user.borrowedBooks < maxBooks]
    Emprunté --> Disponible : returnBook()
    Emprunté --> EnRetard : checkOverdue()\n[date > dueDate]
    EnRetard --> Disponible : returnBook()
    EnRetard --> EnRetard : notify(user)\n[rappel envoyé]

    Disponible --> [*] : removeBook()
```

---

## 4. Modélisation des données, fonctionnelle et comportementale

### 4.1 Modèle de données (structure)

```
UTILISATEUR
├── id         : entier (clé primaire)
├── name       : chaîne
├── email      : chaîne (unique)
├── type       : "Étudiant" | "Enseignant"
├── studentId  : chaîne (si Étudiant)
└── department : chaîne (si Enseignant)

LIVRE
├── id        : entier (clé primaire)
├── title     : chaîne
├── author    : chaîne
├── isbn      : chaîne (unique)
└── available : booléen

TRANSACTION
├── id          : entier (clé primaire)
├── userId      : entier (clé étrangère → UTILISATEUR)
├── bookId      : entier (clé étrangère → LIVRE)
├── borrowDate  : date
├── dueDate     : date
├── returnDate  : date | null
└── returned    : booléen
```

### 4.2 Modèle fonctionnel

```
emprunterLivre(userId, bookId):
  1. Vérifier que l'utilisateur existe
  2. Vérifier que le livre existe et est disponible
  3. Vérifier que l'utilisateur n'a pas atteint sa limite
  4. Marquer le livre comme indisponible
  5. Créer une transaction avec dueDate = aujourd'hui + 14 jours
  6. Retourner la transaction

rendreUnLivre(transactionId):
  1. Trouver la transaction
  2. Si en retard → notifier l'utilisateur
  3. Marquer la transaction comme rendue
  4. Marquer le livre comme disponible

vérifierRetards():
  POUR CHAQUE transaction non rendue:
    SI aujourd'hui > dueDate:
      Notifier l'utilisateur concerné
```

### 4.3 Modèle comportemental

```mermaid
graph TD
    Start([Début]) --> Login{Authentification}
    Login -->|Membre| MenuMembre[Menu Membre]
    Login -->|Bibliothécaire| MenuAdmin[Menu Admin]

    MenuMembre --> Recherche[Rechercher un livre]
    MenuMembre --> Emprunt[Emprunter un livre]
    MenuMembre --> Retour[Rendre un livre]
    MenuMembre --> MesLivres[Voir mes livres empruntés]

    MenuAdmin --> AjouterLivre[Ajouter un livre]
    MenuAdmin --> GererMembres[Gérer les membres]
    MenuAdmin --> VoirRetards[Consulter les retards]
    MenuAdmin --> Recherche

    Retards{Retards détectés?}
    VoirRetards --> Retards
    Retards -->|Oui| Notification[Envoyer notifications]
    Retards -->|Non| Fin([Fin])
    Notification --> Fin
```

---

## 5. De l'abstraction à l'implémentation

### 5.1 Pseudocode — Classe Book

```
CLASSE Book:
  ATTRIBUTS:
    id, title, author, isbn
    available = VRAI

  METHODE isAvailable():
    RETOURNER available

  METHODE borrow():
    SI available:
      available = FAUX
    SINON:
      LEVER ERREUR "Livre déjà emprunté"

  METHODE return():
    available = VRAI
```

### 5.2 Pseudocode — Singleton LibrarySystem

```
CLASSE LibrarySystem:
  ATTRIBUT STATIQUE _instance = NULL

  METHODE STATIQUE getInstance():
    SI _instance == NULL:
      _instance = NOUVEAU LibrarySystem()
    RETOURNER _instance

  METHODE borrowBook(userId, bookId):
    user = trouverUtilisateur(userId)
    book = trouverLivre(bookId)

    SI PAS book.isAvailable():
      RETOURNER ERREUR "Livre non disponible"
    SI user.borrowedBooks.taille >= user.getMaxBooks():
      RETOURNER ERREUR "Limite atteinte"

    book.borrow()
    user.borrowedBooks.ajouter(book)
    transaction = NOUVEAU BorrowTransaction(user, book)
    transactions.ajouter(transaction)
    RETOURNER transaction
```

### 5.3 Extrait de code — Classe Book (JavaScript)

```javascript
class Book {
  constructor(id, title, author, isbn) {
    this.id        = id;
    this.title     = title;
    this.author    = author;
    this.isbn      = isbn;
    this.available = true;        // encapsulation : état interne
  }

  isAvailable() { return this.available; }

  borrow() {
    if (!this.available) throw new Error(`"${this.title}" est déjà emprunté`);
    this.available = false;
  }

  return_() {
    this.available = true;
  }

  toString() {
    return `"${this.title}" — ${this.author} [${this.available ? "Disponible" : "Emprunté"}]`;
  }
}
```

### 5.4 Extrait de code — Factory Pattern (JavaScript)

```javascript
class UserFactory {
  static _idCounter = 1;

  static createUser(type, name, email, extra = {}) {
    const id = UserFactory._idCounter++;
    if (type === "student") return new Student(id, name, email, extra.studentId);
    if (type === "teacher") return new Teacher(id, name, email, extra.department);
    throw new Error(`Type inconnu : ${type}`);
  }
}
```

### 5.5 Extrait de code — Observer Pattern (JavaScript)

```javascript
// Sujet (User) — notifie ses observateurs
class User {
  constructor(id, name, email) {
    this.id        = id;
    this.name      = name;
    this.email     = email;
    this._observers = [];
  }

  addObserver(obs)    { this._observers.push(obs); }
  removeObserver(obs) { this._observers = this._observers.filter(o => o !== obs); }

  notify(message) {
    this._observers.forEach(obs => obs.update(this, message));
  }
}

// Observateur (NotificationService)
class NotificationService {
  update(user, message) {
    console.log(`📬 Notification → ${user.name} : ${message}`);
  }
}
```

---

## Récapitulatif des patterns appliqués

| Pattern | Classe | Objectif |
|---|---|---|
| **Singleton** | `LibrarySystem` | Une seule instance centrale du système |
| **Factory** | `UserFactory` | Créer Student ou Teacher sans connaître les classes |
| **Observer** | `User` + `NotificationService` | Notifier automatiquement en cas de retard |
| **Héritage** | `User → Student / Teacher` | Comportement partagé, spécialisation par sous-classe |
| **Encapsulation** | `Book.available` | État interne protégé, modifiable uniquement via méthodes |
