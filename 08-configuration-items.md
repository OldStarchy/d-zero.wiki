## Sync API

This CI defines the protocol for communication between the Host Instance and Member Instances of a Room via the Server.

GM's need to be able to create Rooms, which at this stage consist of an Initiative Table dataset and Unique Creature dataset.
This data can be stored in LocalStorage on the GM's device for re-use across Rooms.

GM's can then host the room via a Server, which creates a shareable room code and unique membership tokens per connected instance.

Players use the room code to connect their devices which will then begin realtime sync with the GM.

The Room api will then provide players access to room information

* Updates to the Initiative Table dataset (realtime sync)
* Read/Write access to Unique Creature data (permission system TBD)

```ts
class RoomNotFoundError extends Error {}
class ConnectionFailedError extends Error {}

interface RoomMeta {
    // TBC
    name: string;
}

interface HostedRoom {
    // TODO: consider mongodb-like (mongoose) layer around localstorage (or
    // IndexedDB)
    /**
     * Creates a new room as a GM backed by LocalStorage
     */
    static create(meta: RoomMeta): HostedRoom;

    /**
     * Rejoins an existing room via a membership token
     * 
     * Throws: ConnectionFailedError if the serverApi is inaccessible
     * Throws: RoomNotFoundError if the associated room no longer exists
     */
    static reconnect(serverApi: ServerApi, token: MembershipToken): Promise<HostedRoom>;

    readonly meta: DocumentApi<RoomMeta>;
    /**
     * Provides access to the database of creatures
     */
    readonly creatures: CreatureCollection;
    readonly members: MembersCollection;
    // TODO: memos etc. (arbitrary things that people want to share with others)

    // TODO: permissions for read/write meta and creatures

    /**
     * Connects to a Server to allow remote participants to join the Room via a
     * server.
     * 
     * A room can only be published to a server once at a time.
     * 
     * ```
     * const publication = await room.publish(new ServerApi(myServerUrl));
     * 
     * console.log(publication.createShareUrl());
     * ```
     */
    publish(serverApi: ServerApi): Promise<RoomPublication>;
    readonly hosts: ReadonlyMap<string, RoomPublication>;

    /**
     * Serves a similar role to publish, but instead allows a popout window
     * to connect (for secondary monitors on the GM's device)
     */
    connectPopout(port: MessagePort);
}

interface RoomPublication {
    readonly token: MembershipToken;
    readonly roomCode: string;
    readonly serverApi: ServerApi;

    createShareUrl(): URL;

    /**
     * Number of clients connected via this publication
     */
    readonly clients: number;

    /**
     * Disconnect all clients and end the publication, invalidating the roomCode
     * and all membership tokens.
     */
    revoke(): Promise<void>;
}

interface JoinedRoom {
    static join(serverApi: ServerApi, roomCode: string): Promise<JoinedRoom>;

    /**
     * Rejoins an existing room via a membership token
     * 
     * Throws: ConnectionFailedError if the serverApi is inaccessible
     * Throws: RoomNotFoundError if the associated room no longer exists
     */
    static reconnect(serverApi: ServerApi, token: MembershipToken): Promise<JoinedRoom>;

    static join(port: MessagePort): Promise<JoinedRoom>;

    readonly meta: DocumentApi<RoomMeta>;
    /**
     * Provides access to the database of creatures
     */
    readonly creatures: CreatureCollection;
    readonly members: MembersCollection;
}

interface ServerApi {
    constructor(hostAddress: string);
    /**
     * Creates a room, granting the GM role to the creator.
     * 
     * The room can be connected to using the Membership Token and shared via the roomCode
     */
    createRoom(): Promise<{ token: MembershipToken, roomCode: string }>;

    /**
     * Joins an existing room shared to a server via [host] with a room
     * code.
     * 
     * Throws: ConnectionFailedError if the serverApi is inaccessible
     * Throws: RoomNotFoundError if the room code is invalid
     */
    join(roomCode: string): Promise<{ token: MembershipToken }>;

    connect(token: MembershipToken): Promise<WebSocket>;
}

interface Collection<T, TFilter> {
    get(filter?: TFilter): Promise<DocumentApi<T>[]>;
    getOne(filter: TFilter): Promise<DocumentApi<T> | null>;
    create(creature: Creature): Promise<DocumentApi<T>>;
}

// TODO: consider "collection view" that wraps (adapter pattern) a collection
// with a permission layer per client.

interface CreatureCollection extends Collection<DocumentApi<T>> {
    getByName(name: string): Promise<CreatureApi | null>;
}

interface DocumentApi<T> {
    readonly data: BehaviorSubject<T>;

    update(changeSet: ChangeSet<T>): Promise<void>;
    delete(): Promise<void>;

    subscribe(callback: (data: T) => void): () => void;
    
    /**
     * Convenience method for `useBehaviorSubject(this.data)`;
     */
    use(): Readonly<T & {id: string}>;
}

interface CreatureApi extends DocumentApi<Creature> {}

interface MemberApi extends DocumentApi<Member> {
    directMessageChannel: Collection<{message: string, time: Date}>;
}
```

```ts
// GM
const room = Room.createLocal();
await room.creatures.create({
    name: 'Sybil Snow',
    race: 'Human',
    ac: 10,
    debuffs: [
        { type: 'Poisoned', duration: 2 },
        { type: 'On Fire', },
    ]
});

const { roomCode } = room.host(new ServerApi(myBackendUrl));

console.log(roomCode);
```

```ts
//Player
const room = await Room.join(new ServerApi(myBackendUrl), roomCode);
localStorage.set('membershipToken', room.membershipToken);

const sybilApi = await room.creatures.getById('Sybil Snow');
if (sybilApi === null) {
    throw new Error('No Sybil');
}

const sybil = sybilApi.data.value;
console.log(`${sybil.name}'s AC is ${sybil.ac}`);

sybilApi.data.pipe(skip(1), uniqueUntilChanged(s => s.ac)).subscribe((sybil) => {
    console.log(`${sybil.name}'s AC is now ${sybil.ac}`);
});

sybilApi
    .data
    .pipe(
        skip(1),
        map(s => s.debuffs),
        uniqueUntilChanged(),
    )
    .subscribe((debuffs) => {
        console.log(JSON.stringify(debuffs));
    });

await sybilApi.update({
    debuffs: {
        selected: [{
            filter: 0,
            merge: {
                duration: { replace: 2 }
            }
        }]
    }
});

```

## Appendix

### ChangeSet

```ts
function applyChangeset<T>(item: Readonly<T>, changeSet: ChangeSet<T>): T;
```

```ts
type AtLeastOne<T> = {
    [K in keyof T]-?: Required<Pick<T, K>> & Partial<Pick<T, Exclude<keyof T, K>>>
}[keyof T];

type Replace<T> = { replace: T };
type Merge<T> = T extends Record<string, unknown>
    ? { merge: { [K in keyof T]?: ChangeSet<T[K]> } }
    : never;
type ArrayChange<T> = T extends Array<infer U>
    ? (
        | AtLeastOne<{
            extend: U[];
            selected: ({ filter: Filter<U> } & ChangeSet<U>)[];
            remove: Filter<U>[];
            reorder?: never;
        }>
        | { reorder: Filter<U>[] }
    )
    : never;

type Filter<T> =
    | number
    | (T extends { id: infer U }
        ? { id: U }
        : never)

type ChangeSet<T> = 
    | undefined
    | Replace<T>
    | Merge<T>
    | ArrayChange<T> & {replace?: undefined};
```
