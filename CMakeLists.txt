CMAKE_MINIMUM_REQUIRED(VERSION 3.5.0)

PROJECT(dgpp_rocksdb VERSION 0.1.0)

SET(CMAKE_BUILD_TYPE "Debug")
SET(CMAKE_CXX_STANDARD 17)
SET(ROCKSDB_DIR "${PROJECT_SOURCE_DIR}/rocksdb")

# 检测并配置不同架构的硬件加速支持
include(CheckCXXSourceCompiles)

# 根据架构配置硬件加速
if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
  # x86_64 架构：检测 SSE4.2 和 PCLMUL 支持
  message(STATUS "Configuring for x86_64 architecture")
  
  if(NOT MSVC)
    set(CMAKE_REQUIRED_FLAGS "-msse4.2 -mpclmul")
  endif()

  CHECK_CXX_SOURCE_COMPILES("
  #include <cstdint>
  #include <nmmintrin.h>
  #include <wmmintrin.h>
  int main() {
    volatile uint32_t x = _mm_crc32_u32(0, 0);
    const auto a = _mm_set_epi64x(0, 0);
    const auto b = _mm_set_epi64x(0, 0);
    const auto c = _mm_clmulepi64_si128(a, b, 0x00);
    auto d = _mm_cvtsi128_si64(c);
    return 0;
  }
  " HAVE_SSE42)

  unset(CMAKE_REQUIRED_FLAGS)

  if(HAVE_SSE42)
    message(STATUS "SSE4.2 and PCLMUL support detected")
    add_definitions(-DHAVE_SSE42)
    add_definitions(-DHAVE_PCLMUL)
    if(NOT MSVC)
      set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -msse4.2 -mpclmul")
    endif()
  else()
    if(APPLE)
      message(STATUS "Assuming SSE4.2 support on macOS x86_64")
      add_definitions(-DHAVE_SSE42)
      add_definitions(-DHAVE_PCLMUL)
      set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -msse4.2 -mpclmul")
    else()
      message(STATUS "SSE4.2 and PCLMUL support not available")
    endif()
  endif()
  
elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|arm64|ARM64")
  # ARM64 架构：检测 ARM64 CRC 支持
  message(STATUS "Configuring for ARM64 architecture")
  
  # 检测 ARM64 CRC 支持
  CHECK_CXX_SOURCE_COMPILES("
  #include <arm_acle.h>
  int main() {
    return __crc32b(0, 0);
  }
  " HAVE_ARM64_CRC)
  
  if(HAVE_ARM64_CRC)
    message(STATUS "ARM64 CRC support detected")
    add_definitions(-DHAVE_ARM64_CRC)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -march=armv8-a+crc")
  else()
    message(STATUS "ARM64 CRC support not available, using software implementation")
  endif()
  
else()
  message(STATUS "Unknown architecture: ${CMAKE_SYSTEM_PROCESSOR}, using software implementation")
endif()

MESSAGE(STATUS "PROJECT_BINARY_DIR =  " ${PROJECT_BINARY_DIR})
MESSAGE(STATUS "PROJECT_SOURCE_DIR =  " ${PROJECT_SOURCE_DIR})
MESSAGE(STATUS "CMAKE_SOURCE_DIR   =  " ${CMAKE_SOURCE_DIR})
MESSAGE(STATUS "ROCKSDB_DIR        =  " ${ROCKSDB_DIR})

INCLUDE_DIRECTORIES(${ROCKSDB_DIR}/include)
INCLUDE_DIRECTORIES( "/usr/local/include")

add_custom_target(BUILD_ROCKSDB
    COMMAND make -j2 shared_lib -C ${ROCKSDB_DIR}
    COMMENT "Building RocksDB"
)

# 在 macOS 上修改 RocksDB 库的安装名称，使其使用相对路径
if(APPLE)
  add_custom_command(TARGET BUILD_ROCKSDB POST_BUILD
    COMMAND install_name_tool -id "@rpath/librocksdb.6.8.dylib" ${ROCKSDB_DIR}/librocksdb.6.8.dylib
    COMMENT "Fixing RocksDB library install name for macOS"
  )
endif()

ADD_EXECUTABLE(dgpp_rocksdb main.cpp)
ADD_DEPENDENCIES(dgpp_rocksdb BUILD_ROCKSDB)
ADD_EXECUTABLE(secondary ./test/secondary.cpp)
ADD_DEPENDENCIES(secondary BUILD_ROCKSDB)
#FIND_LIBRARY(LIB_GFLAGS gflags)
FIND_LIBRARY(LIB_DL dl)
# 根据平台选择正确的库文件扩展名
if(APPLE)
  set(ROCKSDB_LIB "${ROCKSDB_DIR}/librocksdb.dylib")
else()
  set(ROCKSDB_LIB "${ROCKSDB_DIR}/librocksdb.so")
endif()

# 设置 RPATH 以便可执行文件能自动找到动态库
if(APPLE)
  # macOS 设置 - 指向 rocksdb 子目录
  set_target_properties(dgpp_rocksdb PROPERTIES
    INSTALL_RPATH "@executable_path/rocksdb"
    BUILD_WITH_INSTALL_RPATH TRUE
    MACOSX_RPATH TRUE
  )
  set_target_properties(secondary PROPERTIES
    INSTALL_RPATH "@executable_path/rocksdb"
    BUILD_WITH_INSTALL_RPATH TRUE
    MACOSX_RPATH TRUE
  )
else()
  # Linux 设置
  set_target_properties(dgpp_rocksdb PROPERTIES
    INSTALL_RPATH "$ORIGIN/rocksdb"
    BUILD_WITH_INSTALL_RPATH TRUE
  )
  set_target_properties(secondary PROPERTIES
    INSTALL_RPATH "$ORIGIN/rocksdb"
    BUILD_WITH_INSTALL_RPATH TRUE
  )
endif()

TARGET_LINK_LIBRARIES(dgpp_rocksdb PRIVATE ${ROCKSDB_LIB} ${LIB_DL} pthread)
TARGET_LINK_LIBRARIES(secondary PRIVATE ${ROCKSDB_LIB} ${LIB_DL} pthread)
