add_library(PROTOCOL STATIC)

target_sources(PROTOCOL PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/Src/circle_buffer.c
)

target_include_directories(PROTOCOL
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/Inc 
)


