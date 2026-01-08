cmake_minimum_required(VERSION 3.14)
project(protoc-gen-rust-grpc LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Options
option(BUILD_SHARED_LIBS "Build shared libraries" OFF)
option(PROTOBUF_SRC_DIR "Path to source of protobuf" "") # Required because rust includes is not exported during the build


# Add cmake directory to module path
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

# Find system dependencies
find_package(Protobuf REQUIRED)
find_package(absl REQUIRED)

# Add the protoc-gen-rust-grpc executable
add_executable(protoc-gen-rust-grpc
    src/grpc_rust_plugin.cc
    src/grpc_rust_generator.cc
    src/grpc_rust_generator.h
)

# Link against protobuf and abseil
target_link_libraries(protoc-gen-rust-grpc
    PRIVATE
        protobuf::libprotoc
        protobuf::libprotobuf
        absl::flat_hash_map
        absl::strings
        absl::string_view
)

# Include directories
target_include_directories(protoc-gen-rust-grpc
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${Protobuf_INCLUDE_DIRS}
        ${absl_INCLUDE_DIRS}
        ${PROTOBUF_SRC_DIR}
)

# Set output directory
set_target_properties(protoc-gen-rust-grpc
    PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin
)

# Installation rules
install(TARGETS protoc-gen-rust-grpc
    RUNTIME DESTINATION bin
)

# Print summary
message(STATUS "")
message(STATUS "protoc-gen-rust-grpc configuration summary:")
message(STATUS "  Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "  C++ standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "  Output directory: ${CMAKE_BINARY_DIR}/bin")
message(STATUS "  Protobuf includes OK: ${Protobuf_INCLUDE_DIRS}")
message(STATUS "  Abseil includes OK: ${absl_INCLUDE_DIRS}")

