This documentation provides an in-depth overview of the data structure and relationships within our Firebase databases. This comprehensive guide elucidates the purpose, structure, and relationships of the data, empowering developers to leverage this information when building applications, implementing data queries, and performing database operations. With a clear understanding of the Firebase database schema, developers can confidently navigate and manipulate the data to enhance the functionality, efficiency, and reliability of their features. 

## Firebase Database Overview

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

```ts
interface AccountInterface {
    location: LocationKeyType;
    joined: Timestamp;
    lastUpdated: Timestamp;
}
```

## Organizations Interface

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

## Requests Interface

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

## Threads Interface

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