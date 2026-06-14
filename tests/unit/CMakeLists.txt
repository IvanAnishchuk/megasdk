add_executable(test_unit)

target_sources(test_unit
    PRIVATE
    constants.h
    DefaultedDbTable.h
    DefaultedDirAccess.h
    DefaultedFileAccess.h
    DefaultedFileSystemAccess.h
    FsNode.h
    NotImplemented.h
    utils.h
    WsUploadFilenoHarness.h

    main.cpp
    Arguments_test.cpp
    AttrMap_test.cpp
    Base64_test.cpp
    CacheLRU_test.cpp
    canceller_test.cpp
    ChildNodeLookup_test.cpp
    ChunkMacMap_test.cpp
    Commands_test.cpp
    Crypto_test.cpp
    CurlHttpIoConfig_test.cpp
    cxx20_features_test.cpp
    ExecTimers_test.cpp
    FileFingerprint_test.cpp
    FileFingerprint_CRC_test.cpp
    File_test.cpp
    FileSubType_test.cpp
    FsNode.cpp
    getDefaultLogName.cpp
    hashcash_test.cpp
    Heartbeat_test.cpp
    Logging_test.cpp
    MediaProperties_test.cpp
    MegaApi_test.cpp
    NodeKeyValidation_test.cpp
    NodesMatchedByFsid_test.cpp
    JSON_test.cpp
    JSONNumericParsers_test.cpp
    name_collision_test.cpp
    PayCrypter_test.cpp
    PendingContactRequest_test.cpp
    proxy_test.cpp
    Scoped_timer_test.cpp
    Serialization_test.cpp
    Share_test.cpp
    Sync_conflict_test.cpp
    Sync_test.cpp
    SyncUploadThrottling_test.cpp
    TextChat_test.cpp
    TransferQuotaChecker_test.cpp
    Transfer_test.cpp
    TransferKey_test.cpp
    Transferstats_test.cpp
    User_test.cpp
    user_attributes_test.cpp
    impl/share_test.cpp
    utils.cpp
    utils_test.cpp
    utils_optional_test.cpp
    pwm_file_parser_test.cpp
    pwm_import_validation.cpp
    LRUCache_test.cpp
    MacComparison_test.cpp
    totp_test.cpp
    localpath_test.cpp
    shared_mutex_tests.cpp
    uripath_test.cpp
    Sqlite_test.cpp
    SqliteLexicographicListing_test.cpp
    DateSection_test.cpp
    SqliteNodesPerf_test.cpp
    SqliteDateSectionsPerf_test.cpp
    async_mutex_tests.cpp
    async_mutex_traits_test.cpp
    file_access_tests.cpp
    jsonsplitter_test.cpp
    megaclient_test.cpp
    move_only_function_tests.cpp
    SharedMemoryZone_test.cpp
    sc_streaming_parser_test.cpp
    TestHooks_test.cpp
    WsHandshakeCancel_test.cpp
    WsUpload_test.cpp
    WsUploadFileno_test.cpp
    WsUploadFilenoSeed_test.cpp
    WsQuota_test.cpp
    MediaTs_test.cpp
    MediaTs_db_test.cpp
    NodeComparator_test.cpp
)

target_sources_conditional(test_unit
    FLAG USE_LIBUV
    PRIVATE
    impl/http_streaming_buffer_test.cpp
    impl/tcp_context_pool_test.cpp
)

target_sources_conditional(test_unit
    FLAG ENABLE_ISOLATED_GFX
    PRIVATE
    Isolatedprocess_test.cpp
    GfxCommands_test.cpp
)

target_sources_conditional(test_unit
    FLAG UNIX
    PRIVATE
    FdWatchSet_test.cpp
    PosixWaiter_test.cpp
    PosixConsoleWaiter_test.cpp
)

# Load File Service test sources.
include(file_service/file_service.cmake)

# Link with SDKlib
target_link_libraries(test_unit PRIVATE
                                MEGA::CommonHeaderPaths
                                MEGA::SDKlib
)

# Crypto_test.cpp pulls a libsodium inline (crypto_scalarmult_base) in via the
# SDK headers. sodium is linked PRIVATE to SDKlib, so with a shared SDKlib it is
# not propagated transitively — declare the direct dependency explicitly.
# (System-deps build; the vcpkg path would use unofficial-sodium::sodium.)
if(NOT VCPKG_ROOT)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(unit_sodium REQUIRED IMPORTED_TARGET libsodium)
    target_link_libraries(test_unit PRIVATE PkgConfig::unit_sodium)
else()
    target_link_libraries(test_unit PRIVATE unofficial-sodium::sodium)
endif()

# Sqlite_test.cpp drives the sqlite3 C API directly (sqlite3_exec et al.).
# sqlite3 is linked PRIVATE to SDKlib, so with a shared SDKlib it is not
# propagated transitively — declare the direct dependency explicitly. Mirror
# the two-branch sqlite3 pattern used in tests/integration/CMakeLists.txt.
if(VCPKG_ROOT)
    if(IOS)
        find_package(SQLite3 REQUIRED)
        target_link_libraries(test_unit PRIVATE SQLite::SQLite3)
    else()
        find_package(unofficial-sqlite3 REQUIRED)
        target_link_libraries(test_unit PRIVATE unofficial::sqlite3::sqlite3)
    endif()
else()
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(sqlite3_ut REQUIRED IMPORTED_TARGET sqlite3)
    target_link_libraries(test_unit PRIVATE PkgConfig::sqlite3_ut)
endif()

# utils_test.cpp derives from CurlHttpIO, whose in-class member initializer
# takes the address of curl_slist_free_all (mega/posix/meganet.h). curl is
# linked PRIVATE to SDKlib, so with a shared SDKlib it is not propagated
# transitively — declare the direct dependency explicitly, as
# tests/integration/CMakeLists.txt already does for easy_curl.cpp.
find_package(CURL REQUIRED)
target_link_libraries(test_unit PRIVATE CURL::libcurl)

# WsUpload_test.cpp computes reference checksums with zlib's crc32() directly.
# libSDKlib needs zlib for WebSocket uploads but does not export it, so with a
# shared SDKlib test_unit does not get it — declare the direct dependency.
find_package(ZLIB REQUIRED)
target_link_libraries(test_unit PRIVATE ZLIB::ZLIB)

# Link with the common interface library for the tests.
target_link_libraries(test_unit PRIVATE MEGA::test_tools MEGA::test_common)

# Adjust compilation flags for warnings and errors
target_platform_compile_options(
    TARGET test_unit
    WINDOWS /we4800 # Implicit conversion from 'type' to bool. Possible information loss
    UNIX $<$<CONFIG:Debug>:-ggdb3> -Wall -Wextra -Wconversion
)

if(ENABLE_SDKLIB_WERROR)
    target_platform_compile_options(
        TARGET test_unit
        WINDOWS /WX
        UNIX  $<$<CONFIG:Debug>: -Werror>
    )
endif()
