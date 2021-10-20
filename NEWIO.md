# Module organisation



| Folder | Namespace | Description | Implementation status |
|----|----|----|---|
| `seqan3/io/plain_io` | `seqan3::plain_io` | plaintext files, TSV files, ...| 95% |
| `seqan3/io/map_io` | `seqan3::map_io` | readers/writers for SAM,BAM,CRAM | 5%|
| `seqan3/io/seq_io` | `seqan3::seq_io` | readers/writers for FastA, FastQ ... | 80%|
| `seqan3/io/var_io` | `seqan3::var_io` | readers/writers for VCF, BCF... | 95%|
| `seqan3/io/formats` |  | The actual formats are here | look inside |
| `seqan3/io/stream` |  | `transparent_[i/o]stream` | 90% |

This is currently not reflected in the code completely. I originally had longer names for the folder, but I think that is confusing. They should be the same as the namespaces. `map_io` is currently called `am_io`.

# General structure

The general structure and role of file, format, field is identical to before, except that the files are now called `reader` or `writer`. This follows the notion that a `struct` should be a noun and a function should be a verb. `sequence_file_input` is weird because the thing is not an "input". It also reduces confusion when using the word file (does it refer to our data structure or the thing on the disk).
In the same way, I would like to rename `format_sam` to `sam_format` but I haven't done it, yet.

All formats are now in a separate folder together. Regular users don't need to worry about this folder.

All readers/writers/formats have respective base classes for code sharing. Formats don't know anything about files, e.g. `format_sam` can be used by `seqan3::seq_io::reader` and `seqan3::map_io::reader` "just like that", because the fields that seq_io requests are a subset of those that map_io requests. *Fields that are not required are not parsed into data structures.* 

# Novelties

The transparent iostreams perform compression and decompression automatically (similar to `seqan::virtual_stream`). They can be configured for threads and have sensible defaults (e.g. not using 100 threads for BAM decompression just because you can).

readers are configured to perform as few allocations as possible. `plain_io` (also the TSV parser) is **guaranteed** to never allocate any dynamic memory during the file read. This is almost true for BCF/VCF (depends on a few things). 

There is a new, very simple configuration system. It requires GCC-10 though. I propose switching to GCC-10 anyway, so we can get rid of the range-v3 dependency. I know that I was very insistent on supporting GCC7, but that was also more than two years ago. Time has moved on, there is no stable library yet and if we can get rid of range-v3 and the std module that will make things a lot easier. Even Debian stable ships GCC10 by now. It is even available for Redhat EL7 which was released in 2014.

# Examples

## Transparent streams

```c++
//                        automatic decompression
seqan3::transparent_istream istr{"foobar.txt.gz",  { .buffer_size = 4*1024*1024 /*4MB*/, .threads = 2 }};
//                                                           super simple configuation
```

See https://github.com/h-2/seqan3/blob/NEWIO/include/seqan3/io/stream/transparent_istream.hpp

The configuration is very simple:
  * There is a single `struct` which is easily documented and has visible defaults.
  * You "overwrite" exactly those options that you wish to "overwrite" using designated initialisers.
  * These even works for types and compile-time constants, see below.

## Plain IO

