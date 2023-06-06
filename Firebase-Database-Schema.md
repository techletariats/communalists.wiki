This documentation provides an in-depth overview of the data structure and relationships within our Firebase databases. This comprehensive guide elucidates the purpose, structure, and relationships of the data, empowering developers to leverage this information when building applications, implementing data queries, and performing database operations. With a clear understanding of the Firebase database schema, developers can confidently navigate and manipulate the data to enhance the functionality, efficiency, and reliability of their features. 

Our Firebase database is structured using a combination of Firestore and Realtime Database components.

```ts
interface FirestoreInterface {
    accounts: { [uid: string]: AccountInterface> };
    organizations: { [uid: string]: OrganizationInterface };
    requests: { [uid: string]: RequestAidInterface };
    threads: { [uid: string]: ThreadInterface };
}
```

The Firestore Interface section of the Firebase Database includes collections such as `accounts`, `organizations`, `requests`, and `threads`. Each collection uses a unique identifier (UID) as the key and contains corresponding interfaces to represent the stored data.

```ts
interface RealtimeInterface {
    displayNames: { [uid: string]: string };
}
```

The `displayNames` object within the Realtime Interface associates user UIDs with their corresponding display names.

## Accounts Interface

The `AccountInterface` represents the structure and data associated with user accounts stored in the Firebase Database. It consists of the following fields:

```ts
interface AccountInterface {
    location: LocationKeyType;
    joined: Timestamp;
    lastUpdated: Timestamp;
}
```

1. `location`: This field indicates the location of the user and is represented by the `LocationKeyType`. The LocationKeyType is a custom type that can hold specific location information such as coordinates, addresses, or other location identifiers.
1. `joined`: The joined field denotes the timestamp when the user account was created or when the user joined the platform. It is represented by the `Timestamp` type, which captures the date and time of the event.
1. `lastUpdated`: The lastUpdated field signifies the timestamp of the most recent update or modification to the user account. It is also represented by the `Timestamp` type, providing the date and time of the last update.

## Organizations Interface

The `OrganizationInterface` outlines the structure and data representation for organizations stored in the Firebase Database. It includes the following fields:

```ts
interface OrganizationInterface {
    name: string;
    joined: Timestamp;
    lastUpdated: Timestamp;
    website?: string;
    about?: string;
    phone?: number;
    email?: number;
    moderators: string[];
    members: string[];
    requests?: string[];
}
```

1. `name`: The `name` field holds the name of the organization as a string.
1. `joined`: The `joined` field indicates the timestamp when the organization was created or joined the platform. It is represented by the `Timestamp` type, capturing the date and time of the event.
1. `lastUpdated`: The `lastUpdated` field signifies the timestamp of the most recent update or modification made to the organization's data. It is also represented by the `Timestamp` type, providing the date and time of the last update.
1. `website` (optional): The `website` field contains the organization's website URL as a string. This field is optional and may not be present for all organizations.
1. `about` (optional): The `about` field provides a description or summary of the organization as a string. It is an optional field and may not be populated for all organizations.
1. `phone` (optional): The `phone` field stores the phone number associated with the organization as a number. This field is optional and may not be available for all organizations.
1. `email` (optional): The `email` field holds the email address associated with the organization as a string. It is an optional field and may not be provided for all organizations.
1. `moderators`: The `moderators` field is an array of strings that contains the UIDs of the moderators or administrators associated with the organization. Each UID represents a moderator within the organization.
1. `members`: The `members` field is an array of strings that holds the UIDs of the members associated with the organization. Each UID represents a member within the organization.
1. `requests` (optional): The `requests` field is an array of UIDs that represent requests to join an organization. Each request UID represents an account requesting to join the organization. This field is optional and may be empty if there are no requests to join the organization.

## Requests Interface

The `RequestAidInterface` defines the structure and data representation for aid requests stored in the Firebase Database. It encompasses the following fields:

```ts
interface RequestAidInterface {
    name: string;
    email: string;
    phone: string;
    location: LocationKeyType;
    language: LanguageKeyType;
    method: MethodKeyType;
    health: string;
    needs: string;
    stage: StageKeyType;
    timestamp: Timestamp;
    driver: string;
    hasDriver: boolean;
    coordinator: string;
    organizations: string[];
}
```

1. `name`: The `name` field stores the name associated with the aid request as a string.
1. `email`: The `email` field holds the email address of the requester as a string.
1. `phone`: The `phone` field contains the phone number of the requester as a string.
1. `location`: The `location` field represents the location associated with the aid request. It utilizes the `LocationKeyType`, a custom type that can hold specific location information such as coordinates, addresses, or other location identifiers.
1. `language`: The `language` field denotes the preferred language of communication for the requester and is represented by the `LanguageKeyType`.
1. `method`: The `method` field indicates the preferred method of aid delivery or assistance and is represented by the `MethodKeyType`.
1. `health`: The `health` field provides information about the health condition or specific health-related needs of the requester as a string.
1. `needs`: The `needs` field describes the specific aid or assistance required by the requester as a string.
1. `stage`: The `stage` field represents the current stage or status of the aid request and is represented by the `StageKeyType`.
1. `timestamp`: The `timestamp` field denotes the timestamp when the aid request was made. It is represented by the Timestamp type, capturing the date and time of the event.
1. `driver`: The `driver` field holds the UID or name of the assigned driver, if applicable, as a string.
1. `hasDriver`: The `hasDriver` field is a boolean value indicating whether a driver has been assigned to the aid request.
1. `coordinator`: The `coordinator` field contains the UID or name of the coordinator assigned to handle the aid request as a string.
1. `organizations`: The `organizations` field is an array of strings that stores the UIDs of the organizations with permission to view the aid request. Each string represents an organization that can provide assistance.

## Threads Interface

The `ThreadInterface` defines the structure and data representation for threaded discussions stored in the Firebase Database. It includes the following fields:

```ts
interface ThreadInterface {
    comments: {
        timestamp: Timestamp;
        body: string;
        user: string;
        isArchived: boolean;
    }[];
    lastModified: Timestamp;
}
```

1. `comments`: The `comments` field is an array that contains objects representing individual comments within the thread. Each comment object includes the following properties:
    1. `timestamp`: The `timestamp` property denotes the timestamp when the comment was posted, represented by the `Timestamp` type.
    1. `body`: The `body` property holds the content or body of the comment as a string.
    1. `user`: The `user` property stores the UID of the user who posted the comment as a string.
    1. `isArchived`: The `isArchived` property is a boolean value indicating whether the comment has been archived.
1. `lastModified`: The `lastModified` field indicates the timestamp when the thread was last modified. It is represented by the `Timestamp` type, capturing the date and time of the most recent modification.