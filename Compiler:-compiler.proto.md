```protobuf
syntax = "proto2";

package compiler;

message ClientLibrary {
  optional string blueprint     = 1;
  repeated ProtoFile protobufs  = 2;
  optional string version       = 3;
}

message CompiledClientLibrary {
  repeated File files  = 1;
}

message Context {

}

message Error {
  enum CODE {

  }

  optional Error.Code code  = 1;
  optional string message   = 2;
}

message File {
  optional string path      = 1;
  optional string filename  = 2;
  optional string contents  = 3;
}

message ProtoFile {
  optional string filename  = 1;
  optional string contents  = 2;
}
```