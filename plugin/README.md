# Ionic Portals

Plugin SDK for Ionic Portals

## Install

```bash
npm install @ionic/portals
```

Requires `@capacitor/core` 9 or later.

## API

- [`getInitialContext()`](#getinitialcontext)
- [`publish(...)`](#publish)
- [`subscribe(...)`](#subscribe)
- [Interfaces](#interfaces)

### getInitialContext()

```typescript
getInitialContext<T = unknown>() => InitialContext<T> | undefined
```

Returns the initial context provided by the native application. When the web app is running in a Portal, this is always defined and includes `name`.

**Returns:** <code><a href="#initialcontext">InitialContext</a>&lt;T&gt; | undefined</code>

---

### publish(...)

```typescript
publish<TMessage extends PortalMessage>(message: TMessage) => Promise<void>
```

Publishes a message to a topic that the native application can subscribe to.

| Param         | Type                                                     |
| ------------- | -------------------------------------------------------- |
| **`message`** | <code><a href="#portalmessage">PortalMessage</a></code>  |

**Returns:** <code>Promise&lt;void&gt;</code>

---

### subscribe(...)

```typescript
subscribe<T = unknown>(topic: string, callback: (result: PortalMessage<T>) => void) => Promise<PluginListenerHandle>
```

Listens for messages the native application publishes to `topic`. Call `remove()` on the returned handle to stop listening.

| Param          | Type                                                                                  |
| -------------- | ------------------------------------------------------------------------------------- |
| **`topic`**    | <code>string</code>                                                                   |
| **`callback`** | <code>(result: <a href="#portalmessage">PortalMessage</a>&lt;T&gt;) =&gt; void</code> |

**Returns:** <code>Promise&lt;PluginListenerHandle&gt;</code>

```typescript
const handle = await subscribe<string>('greeting', ({ data }) => console.log(data));
// later
await handle.remove();
```

---

### Interfaces

#### InitialContext

| Prop         | Type                                    |
| ------------ | --------------------------------------- |
| **`name`**   | <code>string</code>                     |
| **`value`**  | <code>T</code>                          |
| **`assets`** | <code>{ [key: string]: string; }</code> |

#### PortalMessage

| Prop        | Type                |
| ----------- | ------------------- |
| **`topic`** | <code>string</code> |
| **`data`**  | <code>TData</code>  |
