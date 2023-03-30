ST.DB is laid out as a little-endian file describing the soundtracks and songs resident on the Xbox. There are three structures used to describe this data detailed below.

## Structures
Each structure is 512 bytes in size making it easy to parse the file by striding a fixed amount. Padding only noted to account for alignment.

### Header
    struct header_s
    {
        uint32_t magic;              // Always 0x00000001
        uint32_t numSoundtracks;     // Number of soundtrack structures described in file
        uint32_t nextSoundtrackId;   // Used by Xbox to remember last played soundtrack to resume playback
        uint32_t soundtrackIds[100]; // List of soundtrack IDs available on Xbox. Max 100
        uint32_t nextSongId;         // Used by Xbox to remember last played song to resume playback
        uint8_t  padding[96];        // Padding mostly useful for reading without seeking
    };

### Soundtrack
There are a maximum of 84 song groups associated with each soundtrack, and each song group can be associated with a maximum of 6 songs, meaning there is a maximum of 504 songs per soundtrack.

    struct soundtrack_s
    {
        uint32_t magic;            // Always 0x00021371
        uint32_t id;               // Soundtrack ID. 0-99 (0x0 - 0x63)
        uint32_t numSongs;         // Number of songs in soundtrack
        uint32_t songGroupIds[84]; // List of song group IDs associated with this soundtrack. Max 84
        uint32_t totalTimeMs;      // Total runtime of all songs associated with this soundtrack in ms   
        char16_t name[64];         // Name of soundtrack. Max length 64 (no need for null terminator?)
        uint8_t  padding[32];      // Padding mostly useful for reading without seeking
    };

### Song Group
There are a maximum of 6 songs associated with each song group, and each song group is exclusive to a soundtrack.

    struct song_group_s
    {
        uint32_t magic;         // Always 0x00031073
        uint32_t soundtrackId;  // Soundtrack ID this song group is associated with
        uint32_t id;            // Song group ID. 0-?
        uint32_t pad;           // Unknown. Usually 0x00000001
        uint32_t songId[6];     // List of song IDs associated with this song group. Max 6
        uint32_t songTimeMs[6]; // List of song lengths in ms. Max 6
        char16_t songName[192]; // List of song names, 32 char16s each (no need for null terminator?). Max 6
        uint8_t  padding[64];   // Padding mostly useful for reading without seeking
    };

## Layout
ST.DB is laid out with fixed addresses for sections of the file. Padding is arbitrary with fixed increments between the start of each section.

| Address |     Data     |
| :-----: | :----------: |
| 0x0000  |    Header    |
| 0x0200  | Soundtrack 1 |
| 0x0400  | Soundtrack 2 |
|   ...   | Soundtrack n |
| 0xCA00  | Song Group 1 |
| 0xCC00  | Song Group 2 |
|   ...   | Song Group n |

## File Structure
The songs themselves are encoded in WMA8 at 128 kbps CBR with a 44.1 kHz sample rate, 16/32-bit depth, and in stereo. They are laid out on the E: drive in their folders corresponding to a song group. The root directory is `E:\TDATA\FFFE0000\music` and each subdirectory is a 0-padded 4 digit decimal integer corresponding to the song group ID. Within each folder lies the actual WMA files which are 0-padded 8 digit decimal integers corresponding to their song IDs, with a .wma extension.

    E:\TDATA\FFFE0000\music\
                             0000\
                                   00000000.wma
                                   00000001.wma
                                   ...
                                   00000005.wma
                             0001\ 
                                   00000006.wma
                                   00000007.wma
                                   ...
                                   00000011.wma
                             ...
                             8399\
                                   00050394.wma
                                   00050395.wma
                                   ...
                                   00050399.wma
