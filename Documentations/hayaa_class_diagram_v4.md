# Hayaa — Blood Donation Platform
## Class Diagram v4 (Mermaid)

> Please render this as a professional UML Class Diagram.
> SQL Server entities are marked with [SQL].
> MongoDB entities are marked with [MongoDB].
> Use standard UML notation: inheritance arrows, composition diamonds, association arrows.
> Group SQL entities in blue, MongoDB entities in green, Enumerations in grey.

```mermaid
classDiagram

    %% ─────────────────────────────────────────
    %% IDENTITY LAYER [SQL Server]
    %% ─────────────────────────────────────────

    class ApplicationUser {
        [SQL - ASP.NET Identity Base]
        +Guid Id
        +bool IsActive
        +double Latitude
        +double Longitude
        +string City
        +string Governorate
        +string Address
        +DateTime CreatedAt
        +DateTime LastLoginAt
        +bool NotificationsEnabled
        +string TelegramChatId
        +string Code [EncryptColumn - email confirm]
        +ICollection~UserRefreshToken~ UserRefreshTokens
    }

    class UserRefreshToken {
        [SQL]
        +int Id
        +Guid UserId
        +string Token
        +string RefreshToken
        +string JwtId
        +bool IsUsed
        +bool IsRevoked
        +DateTime AddedTime
        +DateTime ExpiryDate
    }

    class Donor {
        [SQL - Extends ApplicationUser]
        +BloodType BloodType
        +string NameEN
        +string NameAR
        +Gender Gender
        +DateTime DateOfBirth
        +string Bio
        +string AvatarUrl
        +bool IsAvailableToDonate
        +bool ReminderEnabled
        +DateTime LastDonationDate
        +int TotalDonations
        +bool IsEligible()
        +int DaysUntilEligible()
    }

    class GuestUser {
        [SQL - Extends ApplicationUser]
        [Blood recipient - same person as unauthenticated visitor]
        +string NameEN
        +string NameAR
        +string AvatarUrl
    }

    class Hospital {
        [SQL - Extends ApplicationUser]
        +string HospitalNameEN
        +string HospitalNameAR
        +string LicenseNumber
        +string LogoUrl
        +HospitalStatus Status
        +decimal PricePerUnit
        +decimal AverageRating
        +DateTime ApprovedAt
        +Guid ApprovedByAdminId
        +string RejectionReason
    }

    class Admin {
        [SQL - Extends ApplicationUser]
    }

    ApplicationUser <|-- Donor
    ApplicationUser <|-- GuestUser
    ApplicationUser <|-- Hospital
    ApplicationUser <|-- Admin
    ApplicationUser "1" --> "0..*" UserRefreshToken : has

    %% ─────────────────────────────────────────
    %% DONATION [SQL Server]
    %% ─────────────────────────────────────────

    class DonationRequest {
        [SQL]
        +Guid Id
        +Guid DonorId
        +Guid HospitalId
        +DonationRequestStatus Status
        +DateTime RequestedAt
        +DateTime RespondedAt
        +string HospitalNote
        +bool IsRated
    }

    Donor "1" --> "0..*" DonationRequest : submits
    Hospital "1" --> "0..*" DonationRequest : receives

    %% ─────────────────────────────────────────
    %% BLOOD DELIVERY & PAYMENTS [SQL Server]
    %% ─────────────────────────────────────────

    class BloodDeliveryOrder {
        [SQL]
        +Guid Id
        +Guid GuestUserId
        +Guid HospitalId
        +BloodType BloodType
        +int Units
        +string DeliveryAddress
        +decimal TotalAmount
        +OrderStatus Status
        +PaymentMethod PaymentMethod
        +string PaymentReferenceId
        +DateTime OrderedAt
        +bool IsRated
    }

    class GuestUserSnapshot {
        [SQL - Value Object inside BloodDeliveryOrder]
        +string FullName
        +string PhoneNumber
        +string City
        +string Address
    }

    BloodDeliveryOrder *-- GuestUserSnapshot : contains (immutable)
    GuestUser "1" --> "0..*" BloodDeliveryOrder : places
    Hospital "1" --> "0..*" BloodDeliveryOrder : fulfills

    %% ─────────────────────────────────────────
    %% HOSPITAL RATING [SQL Server]
    %% ─────────────────────────────────────────

    class HospitalRating {
        [SQL]
        +Guid Id
        +Guid HospitalId
        +Guid ReviewerId
        +ReviewerType ReviewerType
        +int Stars
        +string Comment
        +DateTime SubmittedAt
        +Guid? DonationRequestId
        +Guid? BloodDeliveryOrderId
    }

    Donor "1" --> "0..*" HospitalRating : submits after donation
    GuestUser "1" --> "0..*" HospitalRating : submits after order
    Hospital "1" --> "0..*" HospitalRating : receives

    %% ─────────────────────────────────────────
    %% WALLET [SQL Server]
    %% ─────────────────────────────────────────

    class HospitalWallet {
        [SQL]
        +Guid Id
        +Guid HospitalId
        +decimal Balance
        +DateTime LastUpdatedAt
    }

    class WalletTransaction {
        [SQL]
        +Guid Id
        +Guid WalletId
        +decimal Amount
        +TransactionType Type
        +string ReferenceId
        +string Description
        +DateTime CreatedAt
    }

    Hospital "1" -- "1" HospitalWallet : owns
    HospitalWallet "1" --> "0..*" WalletTransaction : records

    %% ─────────────────────────────────────────
    %% BLOOD INVENTORY [SQL Server]
    %% ─────────────────────────────────────────

    class BloodInventoryItem {
        [SQL]
        +Guid Id
        +Guid HospitalId
        +BloodType BloodType
        +int UnitsAvailable
        +DateTime LastUpdatedAt
    }

    Hospital "1" --> "0..*" BloodInventoryItem : manages

    %% ─────────────────────────────────────────
    %% DONOR-HOSPITAL SEARCH [SQL Server]
    %% Many-to-Many — FR-016 (Donor searches Hospitals)
    %%              — FR-024 (Hospital searches Donors)
    %% ─────────────────────────────────────────

    class DonorHospitalSearch {
        [SQL - Junction Entity]
        +Guid Id
        +Guid DonorId
        +Guid HospitalId
        +SearchInitiator InitiatedBy
        +SearchType SearchType
        +double DistanceKm
        +BloodType? FilterBloodType
        +string? FilterHospitalName
        +DateTime SearchedAt
    }

    Donor "1" --> "0..*" DonorHospitalSearch : appears in search
    Hospital "1" --> "0..*" DonorHospitalSearch : appears in search

    %% ─────────────────────────────────────────
    %% POSTS [MongoDB]
    %% ─────────────────────────────────────────

    class Post {
        [MongoDB]
        +ObjectId Id
        +string AuthorId
        +UserRole AuthorType
        +string Title
        +string Body
        +PostType Type
        +BloodType BloodType
        +PostStatus Status
        +DateTime CreatedAt
        +DateTime ClosedAt
    }

    %% ─────────────────────────────────────────
    %% REAL-TIME CHAT [MongoDB]
    %% ─────────────────────────────────────────

    class ChatRoom {
        [MongoDB]
        +ObjectId Id
        +string PostId
        +string ResponderId
        +UserRole ResponderType
        +string PostAuthorId
        +UserRole PostAuthorType
        +ChatRoomStatus Status
        +DateTime CreatedAt
        +DateTime ArchivedAt
        +int UnreadCountResponder
        +int UnreadCountAuthor
    }

    class ChatMessage {
        [MongoDB]
        +ObjectId Id
        +string ChatRoomId
        +string SenderId
        +string Body
        +bool IsStructuredConfirmation
        +DateTime SentAt
        +bool IsRead
    }

    class ConfirmationMessagePayload {
        [MongoDB - Embedded in ChatMessage when IsStructuredConfirmation is true]
        +string HospitalName
        +string DonorName
        +string DonationAddress
        +DateTime ConfirmedDonationDate
        +double LocationLatitude
        +double LocationLongitude
        +string GoogleMapsLink
    }

    Post "1" --> "0..10" ChatRoom : spawns
    ChatRoom "1" --> "0..*" ChatMessage : contains
    ChatMessage "0..1" *-- ConfirmationMessagePayload : embeds when structured

    %% ─────────────────────────────────────────
    %% NOTIFICATIONS [MongoDB]
    %% ─────────────────────────────────────────

    class Notification {
        [MongoDB]
        +ObjectId Id
        +string RecipientId
        +string Title
        +string Body
        +NotificationType Type
        +bool IsRead
        +DateTime CreatedAt
    }

    ApplicationUser "1" --> "0..*" Notification : receives
    ApplicationUser "1" --> "0..*" Post : authors

    %% ─────────────────────────────────────────
    %% ENUMERATIONS
    %% ─────────────────────────────────────────

    class UserRole {
        <<enumeration>>
        Donor
        GuestUser
        Hospital
        Admin
    }

    class BloodType {
        <<enumeration>>
        A_Positive
        A_Negative
        B_Positive
        B_Negative
        AB_Positive
        AB_Negative
        O_Positive
        O_Negative
    }

    class Gender {
        <<enumeration>>
        Male
        Female
    }

    class HospitalStatus {
        <<enumeration>>
        PendingApproval
        Active
        Rejected
        Deactivated
    }

    class DonationRequestStatus {
        <<enumeration>>
        Pending
        Confirmed
        Rejected
    }

    class OrderStatus {
        <<enumeration>>
        Pending
        Paid
        Processing
        Dispatched
        Delivered
    }

    class PaymentMethod {
        <<enumeration>>
        Paymob
        FawryPay
    }

    class TransactionType {
        <<enumeration>>
        Credit
        Debit
    }

    class PostType {
        <<enumeration>>
        AvailableToDonate
        BloodRequest
        Campaign
        Awareness
        General
    }

    class PostStatus {
        <<enumeration>>
        Active
        Fulfilled
        Closed
    }

    class ChatRoomStatus {
        <<enumeration>>
        Active
        Archived
    }

    class NotificationType {
        <<enumeration>>
        BloodAlert
        DonationRequestUpdate
        OrderStatusUpdate
        RegistrationUpdate
        ReminderEligible
        NewChatMessage
        NewRating
    }

    class ReviewerType {
        <<enumeration>>
        Donor
        GuestUser
    }

    class SearchInitiator {
        <<enumeration>>
        Donor
        Hospital
    }

    class SearchType {
        <<enumeration>>
        ByName
        ByGPS
        ByBloodType
    }
```

---

## Post Type Authority Matrix (Final)

| Post Type | Author | Respond Button | Chat Parties |
|---|---|---|---|
| `AvailableToDonate` | Donor only | **Guest Users** | Guest User ↔ Donor |
| `BloodRequest` | Guest User | **Donors only** | Donor ↔ Guest User |
| `BloodRequest` | Hospital | **Donors only** | Donor ↔ Hospital |
| `Campaign` | Hospital | Nobody — read-only | — |
| `Awareness` | Hospital | Nobody — read-only | — |
| `General` | Hospital | Nobody — read-only | — |

---

## Actor States (Guest User Clarified)

| State | Description |
|---|---|
| Guest User (unauthenticated) | Browsing without login. Can read all public posts. Redirect to auth on any write action |
| Guest User (authenticated) | Registered blood recipient. Can create BloodRequest posts, respond to AvailableToDonate posts, place blood delivery orders, rate hospitals |

---

## Relationship Summary

| Relationship | Type | Description |
|---|---|---|
| ApplicationUser → Donor | Inheritance | Donor IS-A ApplicationUser |
| ApplicationUser → GuestUser | Inheritance | GuestUser IS-A ApplicationUser |
| ApplicationUser → Hospital | Inheritance | Hospital IS-A ApplicationUser |
| ApplicationUser → Admin | Inheritance | Admin IS-A ApplicationUser |
| ApplicationUser → UserRefreshToken | One-to-Many | User holds many refresh tokens |
| Donor → DonationRequest | One-to-Many | Donor submits many donation requests |
| Hospital → DonationRequest | One-to-Many | Hospital receives many donation requests |
| GuestUser → BloodDeliveryOrder | One-to-Many | Guest User places many orders |
| Hospital → BloodDeliveryOrder | One-to-Many | Hospital fulfills many orders |
| BloodDeliveryOrder → GuestUserSnapshot | Composition | Immutable snapshot at time of order |
| Hospital → HospitalWallet | One-to-One | Each hospital has exactly one wallet |
| HospitalWallet → WalletTransaction | One-to-Many | Wallet records many transactions |
| Hospital → BloodInventoryItem | One-to-Many | Hospital manages inventory per blood type |
| Donor → HospitalRating | One-to-Many | Donor rates hospital after confirmed donation |
| GuestUser → HospitalRating | One-to-Many | Guest User rates hospital after delivered order |
| Donor → DonorHospitalSearch | One-to-Many | Donor appears in many search records |
| Hospital → DonorHospitalSearch | One-to-Many | Hospital appears in many search records |
| Donor ↔ Hospital via DonorHospitalSearch | Many-to-Many | Bidirectional search relationship (FR-016, FR-024) |
| ApplicationUser → Post | One-to-Many | Any authenticated user authors posts |
| Post → ChatRoom | One-to-Many (max 10) | Respondable post spawns up to 10 chat rooms |
| ChatRoom → ChatMessage | One-to-Many | A chat room contains many messages |
| ChatMessage → ConfirmationMessagePayload | Optional Composition | Only for structured hospital confirmation messages |
| ApplicationUser → Notification | One-to-Many | Any user receives many notifications |

---

## Storage Boundaries

| Storage | Entities |
|---|---|
| **SQL Server** | ApplicationUser, Donor, GuestUser, Hospital, Admin, UserRefreshToken, DonationRequest, BloodDeliveryOrder, GuestUserSnapshot, HospitalWallet, WalletTransaction, BloodInventoryItem, HospitalRating, DonorHospitalSearch |
| **MongoDB** | Post, ChatRoom, ChatMessage, ConfirmationMessagePayload, Notification |
| **Redis** | Donor search cache, Hospital listing cache, Blood type data cache |
| **Enums (Data Layer)** | UserRole, BloodType, Gender, HospitalStatus, DonationRequestStatus, OrderStatus, PaymentMethod, TransactionType, PostType, PostStatus, ChatRoomStatus, NotificationType, ReviewerType, SearchInitiator, SearchType |
