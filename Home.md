# Fork - Personal Todos

Just a list of stuff I'd like to look at

-----------

## Fix warnings when building docs

```
rake docs:yard
[mongo] Warning: No private key present, creating unsigned gem.
[mongo] Warning: No private key present, creating unsigned gem.
[warn]: @param tag has unknown parameter name: The
    in file `lib/mongo/session.rb' near line 703
[warn]: @param tag has unknown parameter name: block
    in file `lib/mongo/retryable.rb' near line 154
[warn]: @param tag has unknown parameter name: The
    in file `lib/mongo/grid/file/info.rb' near line 214
[warn]: @param tag has unknown parameter name: The
    in file `lib/mongo/client_encryption.rb' near line 34
[warn]: @param tag has unknown parameter name: ctx
    in file `lib/mongo/crypt/context/context.rb' near line 32
[warn]: @param tag has unknown parameter name: A
    in file `lib/mongo/crypt/context/context.rb' near line 32
[warn]: @param tag has unknown parameter name: The
    in file `lib/mongo/server/connection_pool/populator.rb' near line 28
[warn]: @param tag has unknown parameter name: Session
    in file `lib/mongo/operation/shared/response_handling.rb' near line 72
[warn]: @param tag has unknown parameter name: ctx
    in file `lib/mongo/crypt/context/explicit_decryption_context.rb' near line 29
[warn]: @param tag has unknown parameter name: A
    in file `lib/mongo/crypt/context/explicit_decryption_context.rb' near line 29
[warn]: Unknown tag @raises in file `lib/mongo/crypt/context/explicit_encryption_context.rb` near line 38
[warn]: @param tag has unknown parameter name: ctx
    in file `lib/mongo/crypt/context/explicit_encryption_context.rb' near line 38
[warn]: @param tag has unknown parameter name: A
    in file `lib/mongo/crypt/context/explicit_encryption_context.rb' near line 38
[warn]: @param tag has unknown parameter name: symbol
    in file `lib/mongo/monitoring/event/cmap/connection_check_out_failed.rb' near line 64
[warn]: In file `lib/mongo/error/parser.rb':76: Cannot resolve link to code: from text:
        ...{code: 123, codeName: &#39;foo&#39;}...
[warn]: In file `lib/mongo/uri/srv_protocol.rb':20: Cannot resolve link to hostname from text:
        ...{hostname}...
[warn]: In file `lib/mongo/uri/srv_protocol.rb':20: Cannot resolve link to domainname from text:
        ...{domainname}...
Files:         378
Modules:        92 (   11 undocumented)
Classes:       324 (    2 undocumented)
Constants:     470 (   21 undocumented)
Attributes:    137 (    5 undocumented)
Methods:      1107 (   23 undocumented)
 97.09% documented
```
