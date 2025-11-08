# Product Requirements Document (PRD)
# Dofus Retro Bot - Java 26 + Spring Boot Migration

**Document Version:** 1.0
**Date:** 2025-11-08
**Original Project:** Guinness Bot (Kotlin + Netty)
**Target Stack:** Java 26 + Spring Boot + Java Ecosystem

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [Core Requirements](#core-requirements)
4. [Packet Protocol Specification](#packet-protocol-specification)
5. [Architecture Design](#architecture-design)
6. [Component Specifications](#component-specifications)
7. [Technology Stack](#technology-stack)
8. [Migration Strategy](#migration-strategy)
9. [Non-Functional Requirements](#non-functional-requirements)
10. [Success Criteria](#success-criteria)

---

## 1. Executive Summary

### 1.1 Purpose
This document defines the requirements for migrating the Dofus Retro Guinness Bot from Kotlin to a modern Java 26 + Spring Boot architecture. The focus is on preserving and improving the sophisticated packet handling system while modernizing the technology stack.

### 1.2 Key Objectives
- **Preserve** the annotation-based packet serialization/deserialization system
- **Modernize** with Java 26 features (Records, Pattern Matching, Virtual Threads)
- **Enhance** with Spring Boot ecosystem (Dependency Injection, Configuration, Observability)
- **Maintain** MITM proxy architecture for game client interception
- **Improve** extensibility and maintainability

### 1.3 In Scope
- Complete packet protocol implementation
- MITM proxy server with bidirectional packet interception
- Annotation-based message handling framework
- Controller/Handler architecture for packet processing
- Map data decryption and decompression
- Bot session and account management
- Event-driven scripting system (using Java scripting APIs)

### 1.4 Out of Scope (for Initial Release)
- Native C++ injection components (focus on pure Java solution or separate native bridge)
- GUI/Desktop interface (TornadoFX replacement - console-first approach)
- Automated pathfinding implementation
- Multi-account concurrent management (single bot instance first)

---

## 2. Project Overview

### 2.1 Current State Analysis

**Existing Architecture (Kotlin):**
```
┌─────────────────────────────────────────────────────────────┐
│                    SCRIPT LAYER (Kotlin Scripts)             │
│                    - Dynamic .kts loading                    │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│              CONTROLLER LAYER (@Controller)                  │
│              - LoginController                               │
│              - MovementController                            │
│              - NativeController                              │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│            PROTOCOL LAYER (Packet Handling)                  │
│            - DofusProtocol (Serializer/Deserializer)         │
│            - PacketReader (Field-by-field parser)            │
│            - @Message annotated data classes                 │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│            NETWORK LAYER (Netty/Reactor)                     │
│            - Proxy (MITM server)                             │
│            - ProxyClientContext (per-client state)           │
│            - DelimiterBasedFrameDecoder                      │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│              NATIVE LAYER (C++ JNI)                          │
│              - Process injection                             │
│              - Winsock hooking                               │
└─────────────────────────────────────────────────────────────┘
```

**Key Strengths to Preserve:**
1. **Zero-boilerplate packet handling** - Annotation-driven reflection system
2. **Clean separation of concerns** - Layered architecture
3. **Type-safe message definitions** - Data classes with compile-time validation
4. **Flexible handler system** - Priority-based, pipeline-controlled packet interception
5. **Non-blocking I/O** - Reactive streams for concurrent client handling

**Pain Points to Address:**
1. Manual DI management (no framework)
2. Limited configuration management
3. No built-in metrics/observability
4. Kotlin-specific reflection APIs
5. Complex native integration

---

## 3. Core Requirements

### 3.1 Functional Requirements

#### FR-1: Packet Protocol Implementation
**Priority:** CRITICAL
**Description:** Implement complete Dofus Retro packet protocol with serialization/deserialization

**Sub-requirements:**
- FR-1.1: Support delimiter-based packet format (upstream: `0x00`, downstream: `0x0A 0x00`)
- FR-1.2: Parse field types: String, Int, Long, Float, Char, Nested Objects, Arrays
- FR-1.3: Handle hex-encoded fields with `@Hex` annotation
- FR-1.4: Support multi-level nested delimiters (parent: `|`, child: `;`, grandchild: `,`)
- FR-1.5: Handle fixed-size arrays with `@Size` annotation
- FR-1.6: Handle fixed-byte fields with `@Bytes` annotation
- FR-1.7: Support nullable fields with proper default handling

**Acceptance Criteria:**
```java
// Example message definition should work:
@Message(header = "ALK", source = StreamSource.UPSTREAM, delimiter = "|")
public record CharacterListMessage(
    Long subscriptionTime,
    Integer charactersCount,
    AvailableCharacter[] characters
) {}

@Delimiter(";")
public record AvailableCharacter(
    Integer guid,
    String name,
    Integer level,
    Integer gfxId,
    @Size(3) @Hex Integer[] colors,
    @Delimiter(",") @Size(5) @Hex Integer[] visualStuff,
    Integer sellMode,
    Integer serverId,
    Integer deathCount,
    Integer isLevelMax,
    Integer unknown
) {}
```

#### FR-2: MITM Proxy Server
**Priority:** CRITICAL
**Description:** Implement Man-In-The-Middle proxy server for intercepting game traffic

**Sub-requirements:**
- FR-2.1: Listen on configurable localhost port
- FR-2.2: Accept downstream connections (from game client)
- FR-2.3: Establish upstream connections (to game servers) on-demand
- FR-2.4: Bidirectional packet forwarding with interception hooks
- FR-2.5: Frame decoding using DelimiterBasedFrameDecoder
- FR-2.6: UTF-8 string encoding/decoding
- FR-2.7: Per-client connection state management

**Acceptance Criteria:**
- Proxy accepts multiple concurrent client connections
- Packets flow bidirectionally without loss
- Frame boundaries correctly identified using delimiters
- Connection lifecycle properly managed (open, active, closed)

#### FR-3: Message Handler System
**Priority:** CRITICAL
**Description:** Implement annotation-based message handler framework

**Sub-requirements:**
- FR-3.1: Scan classpath for `@Controller` annotated classes
- FR-3.2: Discover handler methods with `@FromUpstream`, `@FromDownstream`, `@FromAnyStream`
- FR-3.3: Route packets to appropriate handlers based on message type
- FR-3.4: Execute handlers in priority order (HIGHEST → HIGH → DEFAULT → LOW)
- FR-3.5: Support pipeline operations (CONTINUE, BREAK)
- FR-3.6: Support stream operations (FORWARD, DISCARD, MIRROR)
- FR-3.7: Allow packet modification in handlers before forwarding

**Acceptance Criteria:**
```java
@Controller
public class LoginController {

    @FromUpstream(then = StreamOperation.FORWARD)
    public void onCharacterList(ProxyClientContext ctx, CharacterListMessage msg) {
        String characterName = ctx.getBot().getAccount().getDefaultCharacter().getName();
        AvailableCharacter character = Arrays.stream(msg.characters())
            .filter(c -> c.name().equals(characterName))
            .findFirst()
            .orElse(null);

        if (character != null) {
            ctx.upstream().write(new SelectCharacterMessage(character.guid()));
        }
    }
}
```

#### FR-4: Map Data Processing
**Priority:** HIGH
**Description:** Decrypt and decompress map data for navigation

**Sub-requirements:**
- FR-4.1: Decrypt map cell data using private key from `MapDataMessage`
- FR-4.2: Decompress cell data using custom base64-like alphabet
- FR-4.3: Parse 20 cell properties per cell (400 cells per map)
- FR-4.4: Calculate cell coordinates (standard and rotated)
- FR-4.5: Load map metadata from SWF language files
- FR-4.6: Support local caching and remote SWF fetching

**Acceptance Criteria:**
- Map cells correctly parsed with all properties (walkable, line-of-sight, movement cost, etc.)
- Coordinate transformations match original implementation
- Map metadata loaded from Ankama CDN or local cache

#### FR-5: Bot Session Management
**Priority:** HIGH
**Description:** Manage bot instances, accounts, and game sessions

**Sub-requirements:**
- FR-5.1: Account configuration (username, password, characters)
- FR-5.2: Bot instance lifecycle (creation, connection, disconnection)
- FR-5.3: Session state tracking (AWAIT_HELLO, SERVER_LIST, CHARACTER_LIST, IN_GAME)
- FR-5.4: Character selection and auto-login
- FR-5.5: Current map and character state management

#### FR-6: Event System
**Priority:** MEDIUM
**Description:** Implement event-driven scripting system for extensibility

**Sub-requirements:**
- FR-6.1: Define core events (onWorldEnter, onMapChanged, etc.)
- FR-6.2: Script loading mechanism (Java scripting API or plugin system)
- FR-6.3: Event broadcasting to all registered scripts
- FR-6.4: Access to bot session data from scripts

---

## 4. Packet Protocol Specification

### 4.1 Protocol Overview

**Dofus Retro Protocol Characteristics:**
- **Type:** Text-based (UTF-8 encoded strings)
- **Framing:** Delimiter-based (not length-prefixed)
- **Direction:** Bidirectional (client ↔ server)
- **Structure:** Header + Delimited Fields

### 4.2 Packet Format

```
┌─────────────────────────────────────────────────────────────┐
│  HEADER  │  FIELD1  │  FIELD2  │  ...  │  FIELDn  │ DELIMITER│
└─────────────────────────────────────────────────────────────┘
   2-5 chars    variable    variable          variable   1-2 bytes
```

**Components:**
1. **Header:** 2-5 character identifier (e.g., "ALK", "GDM|", "AxK")
2. **Fields:** Variable-length data separated by delimiters
3. **Delimiter:** Stream-specific packet terminator

### 4.3 Delimiters

| Stream Direction | Delimiter | Hex Value | Description |
|-----------------|-----------|-----------|-------------|
| Server → Client (Upstream) | `\0` | `0x00` | Single null byte |
| Client → Server (Downstream) | `\n\0` | `0x0A 0x00` | Newline + null |
| Field Separator (Primary) | `\|` | `0x7C` | Pipe character |
| Field Separator (Secondary) | `;` | `0x3B` | Semicolon |
| Field Separator (Tertiary) | `,` | `0x2C` | Comma |

**Delimiter Hierarchy:**
- Level 1 (Message): `|` - separates top-level fields
- Level 2 (Nested Object): `;` - separates object fields
- Level 3 (Array Elements): `,` - separates array elements

### 4.4 Field Types

| Type | Java Mapping | Example | Notes |
|------|--------------|---------|-------|
| String | `String` | `"JohnDoe"` | UTF-8 encoded |
| Int | `Integer` | `"51"` | Decimal or hex (with @Hex) |
| Long | `Long` | `"2213488584"` | Decimal or hex (with @Hex) |
| Float | `Float` | `"1.5"` | Decimal notation |
| Char | `Character` | `"A"` | Single character |
| Object | Custom Record | - | Nested with delimiter |
| Array | `T[]` | - | Fixed or variable size |

### 4.5 Packet Examples

#### Example 1: Server List (AxK)
```
Raw: "AxK|2213488584|2,0|1,5\0"

Parsed:
- Header: "AxK"
- subscriptionTime: 2213488584 (Long)
- servers: [
    {serverId: 2, charactersCount: 0},
    {serverId: 1, charactersCount: 5}
  ]
```

**Message Definition:**
```java
@Message(header = "AxK", source = StreamSource.UPSTREAM, delimiter = "|")
public record ServersKnownMessage(
    Long subscriptionTime,
    KnownServer[] servers
) {}

@Delimiter(",")
public record KnownServer(
    Integer serverId,
    Integer charactersCount
) {}
```

#### Example 2: Character List (ALK)
```
Raw: "ALK|2213488584|1|80000000;JohnDoe;51;90;FD0000,0,EF0000;970,1B0E,1B0F,,;0;608|||\0"

Parsed:
- Header: "ALK"
- subscriptionTime: 2213488584
- charactersCount: 1
- characters: [
    {
      guid: 80000000,
      name: "JohnDoe",
      level: 51,
      gfxId: 90,
      colors: [0xFD0000, 0x0, 0xEF0000],  // Hex encoded
      visualStuff: [0x970, 0x1B0E, 0x1B0F, null, null],
      sellMode: 0,
      serverId: 608,
      deathCount: null,
      isLevelMax: null,
      unknown: null
    }
  ]
```

#### Example 3: Map Data (GDM|)
```
Raw: "GDM|5381|0429984800|d8a9s0d8a9s0d8...\0"

Parsed:
- Header: "GDM|"
- mapId: 5381
- date: "0429984800" (must be string, can have leading zeros)
- privateKey: "d8a9s0d8a9s0d8..." (encrypted cell data)
```

### 4.6 Serialization Algorithm

**Deserialization Flow:**
```
1. Frame Decoder extracts packet using delimiter
2. Convert ByteBuf to UTF-8 String
3. Find MessageMetadata by matching header prefix
4. Extract data portion (after header)
5. Create PacketReader with field delimiter
6. For each field in message metadata:
   a. If ARRAY or OBJECT: create child reader with nested delimiter
   b. Read next value from current position
   c. Parse based on field type (hex, int, long, etc.)
   d. Handle nullable fields (empty string → null)
7. Instantiate message object via reflection/constructor
8. Return deserialized instance
```

**Serialization Flow:**
```
1. Get @Message annotation from object class
2. Extract header
3. StringBuilder packet = new StringBuilder(header)
4. For each field in declaration order:
   a. Get field value via reflection
   b. If ARRAY: serialize each element with delimiter
   c. If OBJECT: recursively serialize nested object
   d. If primitive: convert to string (hex if @Hex)
   e. Append field delimiter (except last field)
5. Return packet.toString()
```

### 4.7 Special Annotations

```java
/**
 * Marks a class as a network message
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Message {
    String header();                          // Packet identifier
    StreamSource source();                    // UPSTREAM, DOWNSTREAM, ANYSTREAM
    String delimiter() default "|";           // Field separator
}

/**
 * Specifies delimiter for nested objects/arrays
 */
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.FIELD, ElementType.RECORD_COMPONENT})
public @interface Delimiter {
    String value();
}

/**
 * Indicates field is hex-encoded
 */
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.TYPE_USE, ElementType.RECORD_COMPONENT})
public @interface Hex {}

/**
 * Fixed array size
 */
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.RECORD_COMPONENT})
public @interface Size {
    int value();
}

/**
 * Fixed byte count to read
 */
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.RECORD_COMPONENT})
public @interface Bytes {
    int value();
}
```

### 4.8 PacketReader Implementation

**Key Responsibilities:**
- Maintain shared index across parent/child readers
- Support nested delimiter hierarchy (stack-based)
- Read variable-length fields (until delimiter)
- Read fixed-length fields (exact byte count)
- Detect end-of-packet and nested object boundaries

**Core Algorithm:**
```java
public class PacketReader {
    private final int[] sharedIndex;    // Shared across all readers
    private final String packet;
    private final List<Character> stack; // Delimiter hierarchy

    public String readNext(int readExactly) {
        if (readExactly == 0) {
            // Variable-length: read until delimiter
            int startIndex = sharedIndex[0];
            while (delimiterReached() == ReadAction.CONTINUE) {
                sharedIndex[0]++;
            }
            return packet.substring(startIndex, sharedIndex[0] - 1);
        } else {
            // Fixed-length: read exact bytes
            int startIndex = sharedIndex[0];
            sharedIndex[0] += readExactly;
            return packet.substring(startIndex, sharedIndex[0]);
        }
    }

    public PacketReader child(char delimiter) {
        List<Character> newStack = new ArrayList<>(stack);
        newStack.add(delimiter);
        return new PacketReader(sharedIndex, packet, newStack);
    }

    private ReadAction delimiterReached() {
        char current = packet.charAt(sharedIndex[0]);

        // Check if current char matches any delimiter in stack
        for (int i = stack.size() - 1; i >= 0; i--) {
            if (stack.get(i) == current) {
                if (i == stack.size() - 1) {
                    return ReadAction.STOP_HAS_NEXT;
                } else {
                    return ReadAction.STOP_NO_NEXT; // Parent delimiter
                }
            }
        }
        return ReadAction.CONTINUE;
    }
}
```

### 4.9 Message Catalog

**Implemented Messages (from original project):**

| Header | Name | Direction | Purpose |
|--------|------|-----------|---------|
| `AxK` | ServersKnownMessage | Upstream | List available game servers |
| `ALK` | CharacterListMessage | Upstream | List account characters |
| `GDM\|` | MapDataMessage | Upstream | Map cell data (encrypted) |
| `GA` | GameAction | Upstream | Player/NPC actions |
| `Rx` | MountGivenXpMessage | Upstream | Mount XP received (login complete) |
| `AS` | SelectServerMessage | Downstream | Select game server |
| `.{AH}.` | AuthServerInfoMessage | Downstream | Auth server connection info (MITM) |
| `.{GH}.` | GameServerInfoMessage | Downstream | Game server connection info (MITM) |
| `.{GT}.` | GameTicketMessage | Downstream | Game ticket (MITM) |

**Required for Full Implementation:**
- Movement packets (GA with action types)
- Chat packets
- Inventory packets
- Combat packets
- NPC interaction packets
- Trade packets
- Guild packets

---

## 5. Architecture Design

### 5.1 Target Architecture (Java 26 + Spring Boot)

```
┌─────────────────────────────────────────────────────────────┐
│                    SCRIPT/PLUGIN LAYER                       │
│                    - Spring Plugin Architecture              │
│                    - EventListener beans                     │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│              CONTROLLER LAYER (@Component)                   │
│              - LoginController                               │
│              - MovementController                            │
│              - Autowired dependencies                        │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│            SERVICE LAYER (@Service)                          │
│            - DofusProtocolService                            │
│            - MapService                                      │
│            - BotSessionService                               │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│            PROTOCOL LAYER (Packet Handling)                  │
│            - MessageRegistry (startup scan)                  │
│            - PacketSerializer/Deserializer                   │
│            - @Message record definitions                     │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│            NETWORK LAYER (Netty + Spring Integration)        │
│            - ProxyServer (@Component)                        │
│            - ProxyChannelHandler                             │
│            - ConnectionManager                               │
└──────────────────────┬──────────────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────────────┐
│              CONFIGURATION LAYER                             │
│              - application.yml                               │
│              - ProxyConfiguration                            │
│              - AccountConfiguration                          │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Package Structure

```
com.dofusretro.bot
├── DofusRetroApplication.java          # Spring Boot main class
│
├── config/                             # Configuration classes
│   ├── ProxyConfiguration.java         # Proxy server config
│   ├── AccountConfiguration.java       # Account/credentials config
│   └── NettyConfiguration.java         # Netty bootstrap config
│
├── protocol/                           # Packet protocol
│   ├── annotations/                    # Protocol annotations
│   │   ├── Message.java
│   │   ├── Delimiter.java
│   │   ├── Hex.java
│   │   ├── Size.java
│   │   └── Bytes.java
│   │
│   ├── messages/                       # Message definitions
│   │   ├── login/
│   │   │   ├── ServersKnownMessage.java
│   │   │   └── SelectServerMessage.java
│   │   ├── game/
│   │   │   ├── MapDataMessage.java
│   │   │   ├── GameAction.java
│   │   │   └── lobby/
│   │   │       └── CharacterListMessage.java
│   │   └── custom/
│   │       └── AuthServerInfoMessage.java
│   │
│   ├── entities/                       # Nested data structures
│   │   ├── AvailableCharacter.java
│   │   └── KnownServer.java
│   │
│   ├── codec/                          # Serialization/Deserialization
│   │   ├── DofusProtocolCodec.java     # Main codec
│   │   ├── PacketReader.java           # Field parser
│   │   ├── PacketSerializer.java       # Object → String
│   │   └── PacketDeserializer.java     # String → Object
│   │
│   ├── metadata/                       # Runtime metadata
│   │   ├── MessageRegistry.java        # Message lookup
│   │   ├── MessageMetadata.java        # Cached message info
│   │   ├── FieldMetadata.java          # Field type info
│   │   └── MessageNode.java            # Trie structure
│   │
│   └── enums/
│       ├── StreamSource.java           # UPSTREAM/DOWNSTREAM/ANYSTREAM
│       └── FieldType.java              # STRING/INT/LONG/OBJECT/ARRAY
│
├── network/                            # Network/Proxy layer
│   ├── proxy/
│   │   ├── ProxyServer.java            # Main MITM server
│   │   ├── ProxyChannelInitializer.java
│   │   ├── ProxyChannelHandler.java    # Packet routing
│   │   └── ProxyClientContext.java     # Per-client state
│   │
│   ├── stream/
│   │   ├── ProxyStream.java            # Write operations
│   │   └── StreamOperation.java        # FORWARD/DISCARD/MIRROR
│   │
│   └── codec/
│       ├── DofusFrameDecoder.java      # Delimiter-based framing
│       └── DofusFrameEncoder.java      # Add delimiters
│
├── controller/                         # Message handlers
│   ├── LoginController.java
│   ├── MovementController.java
│   └── annotations/
│       ├── Controller.java
│       ├── FromUpstream.java
│       ├── FromDownstream.java
│       └── FromAnyStream.java
│
├── service/                            # Business logic
│   ├── DofusProtocolService.java       # Protocol operations
│   ├── MapService.java                 # Map decryption/loading
│   ├── BotSessionService.java          # Session management
│   ├── SwfService.java                 # SWF data loading
│   └── MessageHandlerService.java      # Handler routing
│
├── domain/                             # Domain entities
│   ├── bot/
│   │   ├── Bot.java                    # Bot instance
│   │   ├── Account.java                # Account credentials
│   │   └── BotSession.java             # Game session state
│   │
│   ├── game/
│   │   ├── WorldMap.java               # Map representation
│   │   ├── MapCell.java                # Cell properties
│   │   └── Character.java              # Character info
│   │
│   └── enums/
│       └── ProxyClientState.java       # Connection state
│
├── event/                              # Event system
│   ├── BotEvent.java                   # Base event
│   ├── MapChangedEvent.java
│   ├── WorldEnterEvent.java
│   └── BotEventPublisher.java
│
└── util/                               # Utilities
    ├── HexUtils.java
    ├── CellCoordinateUtils.java
    └── MapCrypto.java
```

### 5.3 Component Interaction Flow

**Packet Reception Flow:**
```
1. Netty receives bytes from socket
2. DofusFrameDecoder extracts packet using delimiter
3. ProxyChannelHandler receives decoded packet string
4. MessageHandlerService.handle(packet, source):
   a. DofusProtocolCodec.deserialize(packet, source)
   b. MessageRegistry.findMetadata(header) → MessageMetadata
   c. PacketDeserializer.deserialize(data, metadata) → Object
   d. Find registered handlers for message type
   e. Execute handlers in priority order
   f. Check StreamOperation (FORWARD/DISCARD/MIRROR)
   g. If modified, PacketSerializer.serialize(object) → String
   h. ProxyStream.write(packet, destination)
5. DofusFrameEncoder adds delimiter
6. Netty sends to destination socket
```

### 5.4 Dependency Injection Strategy

**Spring Boot Components:**
```java
@Configuration
public class ProtocolConfiguration {

    @Bean
    public MessageRegistry messageRegistry() {
        // Scan and register all @Message classes at startup
        return new MessageRegistry("com.dofusretro.bot.protocol.messages");
    }

    @Bean
    public DofusProtocolCodec protocolCodec(MessageRegistry registry) {
        return new DofusProtocolCodec(registry);
    }
}

@Service
public class MessageHandlerService {

    private final Map<Class<?>, List<HandlerMethod>> handlers;
    private final ApplicationContext context;

    @Autowired
    public MessageHandlerService(ApplicationContext context) {
        this.context = context;
        this.handlers = scanHandlers();
    }

    private Map<Class<?>, List<HandlerMethod>> scanHandlers() {
        // Find all @Controller beans and extract handler methods
        Map<String, Object> controllers = context.getBeansWithAnnotation(Controller.class);
        // ... scan for @FromUpstream/@FromDownstream methods
    }
}
```

---

## 6. Component Specifications

### 6.1 Protocol Layer Components

#### 6.1.1 MessageRegistry
**Responsibility:** Maintain lookup tree of all message types

```java
@Component
public class MessageRegistry implements InitializingBean {

    private final Map<Character, MessageNode> upstreamMessages = new HashMap<>();
    private final Map<Character, MessageNode> downstreamMessages = new HashMap<>();

    @Value("${dofus.protocol.scan-packages}")
    private String scanPackages;

    @Override
    public void afterPropertiesSet() {
        scanAndRegisterMessages();
    }

    private void scanAndRegisterMessages() {
        Reflections reflections = new Reflections(scanPackages);
        Set<Class<?>> messageClasses = reflections.getTypesAnnotatedWith(Message.class);

        for (Class<?> clazz : messageClasses) {
            Message annotation = clazz.getAnnotation(Message.class);
            MessageMetadata metadata = buildMetadata(clazz, annotation);

            Map<Character, MessageNode> tree = switch (annotation.source()) {
                case UPSTREAM, ANYSTREAM -> upstreamMessages;
                case DOWNSTREAM -> downstreamMessages;
            };

            insertIntoTree(tree, annotation.header(), metadata);
        }
    }

    public MessageMetadata findMessage(String packet, StreamSource source) {
        Map<Character, MessageNode> tree = (source == StreamSource.DOWNSTREAM)
            ? downstreamMessages
            : upstreamMessages;

        MessageNode node = null;
        MessageMetadata result = null;

        for (char c : packet.toCharArray()) {
            node = (node == null) ? tree.get(c) : node.getChild(c);
            if (node == null) break;
            if (node.getMessage() != null) result = node.getMessage();
        }

        return result;
    }
}
```

#### 6.1.2 PacketReader
**Responsibility:** Parse delimited fields with nested delimiter support

```java
public class PacketReader {

    private final int[] sharedIndex;      // Shared across parent/child
    private final String packet;
    private final List<Character> delimiterStack;
    private boolean consumed = false;

    public PacketReader(String packet, char delimiter) {
        this.packet = packet;
        this.sharedIndex = new int[]{0};
        this.delimiterStack = new ArrayList<>(List.of(delimiter));
    }

    private PacketReader(int[] sharedIndex, String packet, List<Character> stack) {
        this.sharedIndex = sharedIndex;
        this.packet = packet;
        this.delimiterStack = new ArrayList<>(stack);
    }

    public String readNext(int readExactly) {
        if (consumed || sharedIndex[0] >= packet.length()) {
            return null;
        }

        int startIndex = sharedIndex[0];

        if (readExactly == 0) {
            // Variable-length: read until delimiter
            ReadAction action;
            while ((action = delimiterReached()) == ReadAction.CONTINUE) {
                sharedIndex[0]++;
            }
            if (action == ReadAction.STOP_NO_NEXT) consumed = true;
        } else {
            // Fixed-length: read exact bytes
            sharedIndex[0] += readExactly;
        }

        if (startIndex == sharedIndex[0] - 1) {
            return null; // Empty field
        }

        return packet.substring(startIndex, sharedIndex[0] - 1);
    }

    public PacketReader child(char delimiter) {
        List<Character> newStack = new ArrayList<>(delimiterStack);
        newStack.add(delimiter);
        return new PacketReader(sharedIndex, packet, newStack);
    }

    public boolean hasNext() {
        return !consumed && sharedIndex[0] < packet.length();
    }

    private ReadAction delimiterReached() {
        if (sharedIndex[0] >= packet.length()) {
            consumed = true;
            return ReadAction.STOP_NO_NEXT;
        }

        char current = packet.charAt(sharedIndex[0]);

        // Check from innermost to outermost delimiter
        for (int i = delimiterStack.size() - 1; i >= 0; i--) {
            if (delimiterStack.get(i) == current) {
                if (i == delimiterStack.size() - 1) {
                    return ReadAction.STOP_HAS_NEXT;
                } else {
                    consumed = true;
                    return ReadAction.STOP_NO_NEXT;
                }
            }
        }

        return ReadAction.CONTINUE;
    }

    private enum ReadAction {
        CONTINUE, STOP_HAS_NEXT, STOP_NO_NEXT
    }
}
```

#### 6.1.3 PacketDeserializer
**Responsibility:** Convert packet string to Java object using metadata

```java
@Component
public class PacketDeserializer {

    public Object deserialize(String packet, MessageMetadata metadata) {
        String data = packet.substring(metadata.getHeader().length());
        PacketReader reader = new PacketReader(data, metadata.getDelimiter().charAt(0));

        return deserializeObject(reader, metadata.getFields(), metadata.getRecordClass());
    }

    private Object deserializeObject(PacketReader reader, List<FieldMetadata> fields, Class<?> targetClass) {
        Object[] fieldValues = new Object[fields.size()];

        for (int i = 0; i < fields.size(); i++) {
            FieldMetadata field = fields.get(i);
            fieldValues[i] = deserializeField(reader, field);
        }

        // Use canonical constructor (Java Records)
        return instantiate(targetClass, fieldValues);
    }

    private Object deserializeField(PacketReader reader, FieldMetadata field) {
        return switch (field.getType()) {
            case STRING -> readString(reader, field);
            case INT -> readInt(reader, field);
            case LONG -> readLong(reader, field);
            case FLOAT -> readFloat(reader, field);
            case CHAR -> readChar(reader, field);
            case OBJECT -> deserializeObject(
                reader.child(field.getNestedDelimiter().charAt(0)),
                field.getNestedFields(),
                field.getFieldClass()
            );
            case ARRAY -> deserializeArray(reader, field);
        };
    }

    private Object[] deserializeArray(PacketReader reader, FieldMetadata field) {
        PacketReader arrayReader = reader.child(field.getNestedDelimiter().charAt(0));
        List<Object> elements = new ArrayList<>();

        int size = field.getArraySize();
        int count = 0;

        while ((size == -1 && arrayReader.hasNext()) || (size > 0 && count < size)) {
            Object element = switch (field.getGenericType()) {
                case STRING -> readString(arrayReader, field.withGenericContext());
                case INT -> readInt(arrayReader, field.withGenericContext());
                case LONG -> readLong(arrayReader, field.withGenericContext());
                case OBJECT -> deserializeObject(
                    arrayReader.child(field.getGenericNestedDelimiter().charAt(0)),
                    field.getGenericNestedFields(),
                    field.getGenericClass()
                );
                default -> throw new IllegalArgumentException("Unsupported array type");
            };
            elements.add(element);
            count++;
        }

        return elements.toArray((Object[]) Array.newInstance(field.getGenericClass(), 0));
    }

    private String readString(PacketReader reader, FieldMetadata field) {
        return reader.readNext(field.getByteCount());
    }

    private Integer readInt(PacketReader reader, FieldMetadata field) {
        String value = reader.readNext(field.getByteCount());
        if (value == null || value.isEmpty()) return field.isNullable() ? null : 0;
        return field.isHex() ? Integer.parseInt(value, 16) : Integer.parseInt(value);
    }

    // Similar for readLong, readFloat, readChar...
}
```

### 6.2 Network Layer Components

#### 6.2.1 ProxyServer
**Responsibility:** MITM server lifecycle management

```java
@Component
public class ProxyServer implements DisposableBean {

    private final EventLoopGroup bossGroup;
    private final EventLoopGroup workerGroup;
    private Channel serverChannel;

    @Value("${dofus.proxy.host:127.0.0.1}")
    private String host;

    @Value("${dofus.proxy.port:0}")
    private int port;

    @Autowired
    private ProxyChannelInitializer channelInitializer;

    @PostConstruct
    public void start() throws InterruptedException {
        ServerBootstrap bootstrap = new ServerBootstrap()
            .group(bossGroup, workerGroup)
            .channel(NioServerSocketChannel.class)
            .childHandler(channelInitializer)
            .option(ChannelOption.SO_BACKLOG, 128)
            .childOption(ChannelOption.SO_KEEPALIVE, true);

        ChannelFuture future = bootstrap.bind(host, port).sync();
        serverChannel = future.channel();

        int actualPort = ((InetSocketAddress) serverChannel.localAddress()).getPort();
        log.info("Proxy server started on {}:{}", host, actualPort);
    }

    @Override
    public void destroy() {
        if (serverChannel != null) {
            serverChannel.close();
        }
        workerGroup.shutdownGracefully();
        bossGroup.shutdownGracefully();
    }
}
```

#### 6.2.2 ProxyChannelHandler
**Responsibility:** Route packets between client and server

```java
@Component
@Scope("prototype")
public class ProxyChannelHandler extends ChannelDuplexHandler {

    @Autowired
    private MessageHandlerService handlerService;

    @Autowired
    private DofusProtocolCodec codec;

    private ProxyClientContext context;
    private Channel upstreamChannel;

    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        this.context = new ProxyClientContext(ctx.channel());
        log.info("Client connected: {}", ctx.channel().remoteAddress());
    }

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        String packet = (String) msg;

        // Downstream (client → server)
        handlerService.handle(context, packet, StreamSource.DOWNSTREAM, (result) -> {
            if (result.shouldForward() && upstreamChannel != null) {
                upstreamChannel.writeAndFlush(result.getPacket());
            }
        });
    }

    public void connectUpstream(String host, int port) {
        Bootstrap bootstrap = new Bootstrap()
            .group(context.getChannel().eventLoop())
            .channel(NioSocketChannel.class)
            .handler(new ChannelInitializer<>() {
                @Override
                protected void initChannel(Channel ch) {
                    ch.pipeline()
                        .addLast(new DofusFrameDecoder(StreamSource.UPSTREAM))
                        .addLast(new StringDecoder(StandardCharsets.UTF_8))
                        .addLast(new SimpleChannelInboundHandler<String>() {
                            @Override
                            protected void channelRead0(ChannelHandlerContext upstreamCtx, String packet) {
                                // Upstream (server → client)
                                handlerService.handle(context, packet, StreamSource.UPSTREAM, (result) -> {
                                    if (result.shouldForward()) {
                                        context.getChannel().writeAndFlush(result.getPacket());
                                    }
                                });
                            }
                        });
                }
            });

        bootstrap.connect(host, port).addListener((ChannelFutureListener) future -> {
            if (future.isSuccess()) {
                upstreamChannel = future.channel();
                log.info("Connected to upstream: {}:{}", host, port);
            } else {
                log.error("Failed to connect to upstream", future.cause());
            }
        });
    }
}
```

### 6.3 Controller Layer Components

#### 6.3.1 Message Handler Annotations

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Component
public @interface Controller {}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface FromUpstream {
    StreamOperation then() default StreamOperation.FORWARD;
    HandlerPriority priority() default HandlerPriority.DEFAULT;
    PipelineOperation pipeline() default PipelineOperation.CONTINUE;
}

public enum StreamOperation {
    FORWARD,    // Send to other stream
    DISCARD,    // Don't send
    MIRROR      // Send back to source
}

public enum HandlerPriority {
    HIGHEST(1000),
    HIGH(500),
    DEFAULT(0),
    LOW(-500);

    public final int value;
    HandlerPriority(int value) { this.value = value; }
}

public enum PipelineOperation {
    CONTINUE,   // Process more handlers
    BREAK       // Stop after this handler
}
```

#### 6.3.2 LoginController Example

```java
@Controller
public class LoginController {

    @Autowired
    private BotSessionService sessionService;

    @FromUpstream(then = StreamOperation.FORWARD)
    public void onServerList(ProxyClientContext ctx, ServersKnownMessage msg) {
        Account account = sessionService.getAccount(ctx);
        if (account == null || account.getDefaultCharacter() == null) {
            return;
        }

        int serverId = account.getDefaultCharacter().getServerId();
        boolean serverAvailable = Arrays.stream(msg.servers())
            .anyMatch(s -> s.serverId() == serverId);

        if (serverAvailable) {
            ctx.upstream().write(new SelectServerMessage(serverId));
        }
    }

    @FromUpstream(then = StreamOperation.FORWARD)
    public void onCharacterList(ProxyClientContext ctx, CharacterListMessage msg) {
        Account account = sessionService.getAccount(ctx);
        if (account == null) return;

        String characterName = account.getDefaultCharacter().getName();

        AvailableCharacter character = Arrays.stream(msg.characters())
            .filter(c -> c.name().equals(characterName))
            .findFirst()
            .orElse(null);

        if (character != null) {
            ctx.upstream().write(new SelectCharacterMessage(character.guid()));
        }
    }

    @FromUpstream(then = StreamOperation.FORWARD)
    public void onCharacterSelected(ProxyClientContext ctx, MountGivenXpMessage msg) {
        ctx.setState(ProxyClientState.IN_GAME);
        sessionService.publishEvent(new WorldEnterEvent(ctx.getBot()));
    }
}
```

### 6.4 Service Layer Components

#### 6.4.1 MapService
**Responsibility:** Map data decryption and cell parsing

```java
@Service
public class MapService {

    private static final String HASH = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_";
    private static final String HEX = "0123456789ABCDEF";

    @Autowired
    private SwfService swfService;

    public WorldMap loadMap(int mapId, String date, String privateKey) {
        // 1. Load SWF data
        Map<String, Object> swfData = swfService.getMapData(mapId, date);
        Map<String, Object> langData = swfService.getMapLanguageData(mapId);

        // 2. Extract map metadata
        WorldMap map = new WorldMap(
            mapId,
            (Integer) langData.get("x"),
            (Integer) langData.get("y"),
            (Integer) langData.get("ep"),
            (Integer) langData.get("sa"),
            (Integer) swfData.get("width"),
            (Integer) swfData.get("height"),
            (Integer) swfData.get("capabilities"),
            (Boolean) swfData.get("bOutdoor")
        );

        // 3. Decrypt and decompress cells
        String encryptedMapData = (String) swfData.get("mapData");
        String decryptedData = decryptMapData(encryptedMapData, privateKey);
        MapCell[] cells = uncompressCells(map, decryptedData);

        map.setCells(cells);
        return map;
    }

    private String decryptMapData(String data, String privateKey) {
        String preparedKey = prepareKey(privateKey);
        int checksum = checksum(preparedKey) * 2;

        StringBuilder result = new StringBuilder();
        for (int i = 0; i < data.length(); i += 2) {
            int a = Integer.parseInt(data.substring(i, i + 2), 16);
            int b = preparedKey.charAt((i / 2 + checksum) % preparedKey.length());
            result.append((char) (a ^ b));
        }

        return urlDecode(result.toString());
    }

    private MapCell[] uncompressCells(WorldMap map, String data) {
        int[] indices = new int[data.length()];
        for (int i = 0; i < data.length(); i++) {
            indices[i] = HASH.indexOf(data.charAt(i));
        }

        boolean active = ((indices[0] & 32) >> 5) == 1;
        MapCell[] cells = new MapCell[data.length() / 10];

        for (int i = 0; i < cells.length; i++) {
            cells[i] = uncompressCell(map, i, indices, active);
        }

        return cells;
    }

    private MapCell uncompressCell(WorldMap map, int cellId, int[] data, boolean active) {
        int index = cellId * 10;

        // Extract 20 cell properties using bitwise operations
        boolean lineOfSight = (data[index] & 1) == 1;
        int layerGroundRot = (data[index + 1] & 48) >> 4;
        int groundLevel = data[index + 1] & 15;
        int movement = (data[index + 2] & 56) >> 3;
        int layerGroundNum = ((data[index] & 24) << 6) + ((data[index + 2] & 7) << 6) + data[index + 3];
        // ... more properties

        return new MapCell(
            map, cellId, active, lineOfSight, layerGroundRot,
            groundLevel, movement, layerGroundNum,
            // ... all 20 properties
            getX(cellId, map.getWidth()),
            getY(cellId, map.getWidth()),
            getXRotated(cellId, map.getWidth(), map.getHeight()),
            getYRotated(cellId, map.getWidth(), map.getHeight())
        );
    }

    // Coordinate calculations
    public int getId(int x, int y, int width) {
        return (int) (y * (width - 0.5) + x / 2.0);
    }

    public int getX(int id, int width) {
        return (int) ((id % (width - 0.5)) * 2);
    }

    public int getY(int id, int width) {
        return (int) (id / (width - 0.5));
    }

    // ... rotation calculations
}
```

---

## 7. Technology Stack

### 7.1 Core Technologies

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| **Language** | Java | 26 (LTS) | Modern features: Records, Pattern Matching, Virtual Threads |
| **Framework** | Spring Boot | 3.3+ | DI, Configuration, Auto-configuration, Observability |
| **Network** | Netty | 4.1+ | High-performance async I/O, proven in production |
| **Build Tool** | Maven | 3.9+ | Dependency management, multi-module support |
| **Logging** | SLF4J + Logback | Latest | Standard logging facade |

### 7.2 Spring Boot Modules

- **spring-boot-starter** - Core Spring Boot
- **spring-boot-starter-actuator** - Metrics, health checks
- **spring-boot-starter-validation** - Bean validation
- **spring-boot-configuration-processor** - Configuration metadata

### 7.3 Third-Party Libraries

| Library | Purpose | Version |
|---------|---------|---------|
| Netty | Async network I/O | 4.1.100+ |
| Reflections | Classpath scanning | 0.10+ |
| Jackson | JSON/data binding (for config) | 2.15+ |
| Micrometer | Metrics collection | Latest |
| Commons Codec | Base64, hex encoding | 1.16+ |
| Caffeine | Caching (for maps, SWF data) | 3.1+ |

### 7.4 Java 26 Features Utilized

**Records (JEP 395):**
```java
// Perfect for immutable message DTOs
public record CharacterListMessage(
    Long subscriptionTime,
    Integer charactersCount,
    AvailableCharacter[] characters
) {}
```

**Pattern Matching for switch (JEP 441):**
```java
return switch (fieldType) {
    case STRING -> deserializeString(reader);
    case INT -> deserializeInt(reader);
    case OBJECT -> deserializeObject(reader);
    default -> throw new IllegalArgumentException();
};
```

**Virtual Threads (JEP 444):**
```java
// For blocking operations in async context
executor = Executors.newVirtualThreadPerTaskExecutor();
```

**Sequenced Collections (JEP 431):**
```java
// Better list operations
List<HandlerMethod> handlers = new ArrayList<>();
handlers.addFirst(highPriorityHandler);
```

---

## 8. Migration Strategy

### 8.1 Phase 1: Core Protocol (Weeks 1-3)

**Deliverables:**
- [x] Packet annotation framework (`@Message`, `@Delimiter`, etc.)
- [x] MessageRegistry with classpath scanning
- [x] PacketReader with nested delimiter support
- [x] PacketSerializer and PacketDeserializer
- [x] Core message definitions (Login, CharacterList, MapData)
- [x] Unit tests for serialization/deserialization

**Success Criteria:**
- All test packets from original project deserialize correctly
- Serialization produces identical output to Kotlin version
- Performance: < 1ms deserialization time for complex packets

### 8.2 Phase 2: Network Layer (Weeks 4-5)

**Deliverables:**
- [x] ProxyServer with Netty bootstrap
- [x] DofusFrameDecoder (delimiter-based)
- [x] ProxyChannelHandler for bidirectional routing
- [x] ProxyClientContext state management
- [x] Connection lifecycle management
- [x] Integration tests with mock client/server

**Success Criteria:**
- Proxy accepts connections and forwards packets
- Frame boundaries correctly detected
- Multiple concurrent clients supported
- No packet loss or corruption

### 8.3 Phase 3: Handler Framework (Weeks 6-7)

**Deliverables:**
- [x] MessageHandlerService with handler scanning
- [x] @Controller, @FromUpstream, @FromDownstream annotations
- [x] Handler priority and pipeline execution
- [x] StreamOperation support (FORWARD/DISCARD/MIRROR)
- [x] LoginController with auto-login
- [x] MovementController with map loading

**Success Criteria:**
- Handlers automatically discovered at startup
- Priority ordering works correctly
- Packet modification reflected in forwarded packets
- Auto-login completes successfully

### 8.4 Phase 4: Map Service (Weeks 8-9)

**Deliverables:**
- [x] Map decryption algorithm
- [x] Cell decompression (20 properties)
- [x] Coordinate calculations
- [x] SWF data loading (local + remote)
- [x] Map caching strategy
- [x] WorldMap and MapCell domain models

**Success Criteria:**
- Map cells match original implementation
- All 400 cells correctly parsed
- Performance: < 100ms map load time

### 8.5 Phase 5: Bot Session Management (Weeks 10-11)

**Deliverables:**
- [x] BotSessionService
- [x] Account configuration (YAML-based)
- [x] Bot instance management
- [x] Session state tracking
- [x] Character and world state

**Success Criteria:**
- Bot maintains correct state through login flow
- Multiple accounts configurable
- Session data accessible from controllers

### 8.6 Phase 6: Event System & Extensibility (Weeks 12-13)

**Deliverables:**
- [x] Spring Application Events for bot events
- [x] EventListener beans for custom logic
- [x] Alternative: Plugin architecture with classpath scanning
- [x] Example plugin implementations
- [x] Documentation for plugin developers

**Success Criteria:**
- Events published at correct lifecycle points
- External plugins can be dropped into classpath
- API similar to original Kotlin script system

### 8.7 Phase 7: Production Readiness (Weeks 14-15)

**Deliverables:**
- [x] Comprehensive configuration (application.yml)
- [x] Spring Actuator endpoints
- [x] Metrics and health checks
- [x] Error handling and recovery
- [x] Logging strategy
- [x] Docker containerization
- [x] Documentation (README, API docs)

---

## 9. Non-Functional Requirements

### 9.1 Performance

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Packet deserialization | < 1ms per packet | Micrometer timer |
| Packet serialization | < 0.5ms per packet | Micrometer timer |
| Map loading | < 100ms per map | Micrometer timer |
| Memory per client | < 10MB | JVM heap profiling |
| Proxy throughput | > 10,000 packets/sec | Load testing |
| Startup time | < 5 seconds | Application events |

### 9.2 Scalability

- **Concurrent Clients:** Support at least 10 concurrent bot instances
- **Message Types:** Extensible to 200+ message types
- **Handler Count:** Support 50+ handlers without degradation
- **Virtual Threads:** Leverage for blocking operations (SWF loading, crypto)

### 9.3 Reliability

- **Packet Loss:** 0% under normal conditions
- **Reconnection:** Automatic upstream reconnection on failure
- **Error Recovery:** Graceful handling of malformed packets
- **State Consistency:** Session state survives packet errors

### 9.4 Maintainability

- **Code Coverage:** > 80% unit test coverage
- **Cyclomatic Complexity:** < 15 per method
- **Documentation:** Javadoc for all public APIs
- **Build Time:** < 30 seconds for clean build

### 9.5 Security

- **Credentials:** Never log passwords/tokens
- **Configuration:** Support encrypted properties (Spring Cloud Config)
- **Injection:** Prevent code injection in dynamic features
- **Network:** Bind only to localhost by default

---

## 10. Success Criteria

### 10.1 Functional Completeness

- [ ] All original message types implemented
- [ ] Auto-login works end-to-end
- [ ] Map loading produces identical results
- [ ] Character selection automated
- [ ] Event system functional
- [ ] At least 3 example plugins/listeners

### 10.2 Code Quality

- [ ] No critical SonarQube issues
- [ ] > 80% test coverage
- [ ] All public APIs documented
- [ ] Consistent code style (Checkstyle)
- [ ] Dependency vulnerability scan passes

### 10.3 Performance

- [ ] Deserialization < 1ms (99th percentile)
- [ ] Zero packet loss in 1-hour test
- [ ] < 50MB heap for single bot instance
- [ ] Startup < 5 seconds

### 10.4 Operational

- [ ] Docker image builds successfully
- [ ] Actuator endpoints functional
- [ ] Metrics exported to Prometheus
- [ ] Configuration externalized (12-factor)
- [ ] Graceful shutdown implemented

---

## Appendix A: Configuration Example

```yaml
# application.yml
dofus:
  proxy:
    host: 127.0.0.1
    port: 0  # Random port
    boss-threads: 1
    worker-threads: 4

  protocol:
    scan-packages: com.dofusretro.bot.protocol.messages

  game:
    remote-data-url: http://dl.ak.ankama.com/games/dofusretro/
    local-data-path: ${user.home}/.dofus/data/
    cache-maps: true
    cache-ttl: 3600  # seconds

  accounts:
    - username: ${DOFUS_USERNAME}
      password: ${DOFUS_PASSWORD}
      default-character:
        name: ${DOFUS_CHARACTER_NAME}
        server-id: 608
      scripts:
        - AutoFarm
        - ChatResponder

management:
  endpoints:
    web:
      exposure:
        include: health,metrics,info,loggers
  metrics:
    export:
      prometheus:
        enabled: true

logging:
  level:
    com.dofusretro.bot: DEBUG
    io.netty: INFO
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"
```

---

## Appendix B: Key Differences from Kotlin Version

| Aspect | Kotlin (Original) | Java 26 (Target) | Rationale |
|--------|------------------|------------------|-----------|
| **Data Classes** | `data class` | Java Records | Immutability, conciseness |
| **Null Safety** | Built-in `?` | `@Nullable` annotations | JSR 305 annotations |
| **Coroutines** | Kotlin coroutines | Virtual Threads | Native Java concurrency |
| **Extension Functions** | Yes | Static utility methods | Java limitation |
| **Reflection** | Kotlin Reflect | Java Reflection | Standard Java APIs |
| **DI** | Manual | Spring DI | Framework support |
| **Configuration** | Hardcoded | application.yml | Externalized config |
| **Scripting** | Kotlin Script Engine | Spring Plugins / Java Scripting API | Better integration |
| **Type Inference** | Strong | Pattern matching | Java 26 features |

---

## Appendix C: Packet Decoding Reference

### Quick Reference: Message Headers

| Header | Direction | Message Type | Auto-Login Phase |
|--------|-----------|--------------|------------------|
| `HC` | Upstream | HelloConnectMessage | 1. Initial handshake |
| `Ad` | Upstream | AccountDataMessage | 2. Account credentials |
| `Av` | Upstream | VersionMessage | 3. Client version |
| `AxK` | Upstream | ServersKnownMessage | 4. Server selection |
| `AH` | Upstream | HostMessage | 5. Game server info |
| `ALK` | Upstream | CharacterListMessage | 6. Character selection |
| `GDM\|` | Upstream | MapDataMessage | 7. World entry |
| `AS` | Downstream | SelectServerMessage | Auto-select server |

### Common Field Patterns

```
String field:     name = "JohnDoe"
Int field:        level = "51"
Hex Int field:    color = "FD0000" → 0xFD0000
Nullable field:   deathCount = "" → null
Array (fixed):    @Size(3) colors = "FD0000,0,EF0000"
Array (variable): servers = "2,0|1,5" → 2 elements
Nested object:    character = "80000000;JohnDoe;51;..."
```

### Delimiter Hierarchy Example

```
Message:    ALK|field1|field2|field3
            ↑   ↑
            |   Primary delimiter (|)
            Header

Nested:     field2 = "80000000;JohnDoe;51;90;..."
                     ↑        ↑       ↑   ↑
                     Secondary delimiter (;)

Array:      colors = "FD0000,0,EF0000"
                     ↑      ↑ ↑
                     Tertiary delimiter (,)
```

---

**End of PRD**
