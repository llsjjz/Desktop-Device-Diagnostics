add_library(BSP STATIC)

target_sources(BSP PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/Src/bsp_uart.c
)

target_include_directories(BSP
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/Inc 
)

target_link_libraries(BSP PUBLIC stm32cubemx)
target_link_libraries(BSP PUBLIC PROTOCOL)
