# Step 09: String Encoding

Keywords: `StringEncoding`, XOR decode, local decode wrapper, global constructor, encoded global data

Use this page when strings appear as encoded globals plus private decode helpers.

## Relevant Implementation

- `src/passes/string-encoding/StringEncoding.cpp`
- `src/passes/string-encoding/Routines.cpp`

## Representative Snippets

### Builtin decode routines

```cpp
void decode(char *out, char *in, unsigned long long key, int size) {
  unsigned char *raw_key = (unsigned char*)(&key);
  for (int i = 0; i < size; ++i) {
    out[i] = in[i] ^ raw_key[i % sizeof(key)];
  }
}
```

and:

```cpp
void decode(char *out, char *in, unsigned long long key, int size) {
  unsigned char *raw_key = (unsigned char*)(&key);
  for (int i = 0; i < size; ++i) {
    out[i] = in[i] ^ raw_key[i % sizeof(key)] ^ i;
  }
}
```

Source: `src/passes/string-encoding/Routines.cpp`

### Global encoding path

```cpp
uint64_t Key = RandomGenerator::generateRange(1, Max);
EI.EncodeFn(Encoded.data(), Str.data(), Key, StrSz);

Constant *StrEnc = ConstantDataArray::get(Ctx, Encoded);
G.setConstant(false);
G.setInitializer(StrEnc);

auto *Callee =
    createDecodingTrampoline(G, Op, &*EntryBB->begin(), Key, StrSz, EI);
```

Source: `src/passes/string-encoding/StringEncoding.cpp`

## Artifact Left Behind

- The original string bytes are replaced with XOR-encoded bytes.
- A per-string or per-use decode helper is generated.
- Global mode emits a private constructor that decodes at startup.
- Local mode emits a private wrapper and output buffer for decode-on-use.

## Deobfuscation Logic

1. Identify which decode routine variant is used.
2. Recover the key.
3. Emulate the decode loop once over the encoded bytes.
4. Replace uses of the decode helper with the recovered cleartext string.

## Reconstruction Heuristic

```text
clear[i] = enc[i] ^ key_bytes[i % 8]
```

or:

```text
clear[i] = enc[i] ^ key_bytes[i % 8] ^ i
```

This is fully static if the key and encoded bytes are visible.

## Expected End State

After this step, string references become literal again and many otherwise confusing helper paths disappear.
