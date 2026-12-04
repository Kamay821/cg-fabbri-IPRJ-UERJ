add_executable(hello hello-headless.cpp)
target_link_libraries(hello Vulkan::Vulkan)

add_executable(hello-specs hello-specs.cpp)
target_link_libraries(hello-specs Vulkan::Vulkan)

find_package(X11 REQUIRED)

if(TARGET Vulkan::glslc)
  set(GLSLC_CMD $<TARGET_FILE:Vulkan::glslc>)
elseif(Vulkan_GLSLC_EXECUTABLE)
  set(GLSLC_CMD "${Vulkan_GLSLC_EXECUTABLE}")
else()
  find_program(GLSLC_CMD glslc REQUIRED HINTS "$ENV{VULKAN_SDK}/bin")
endif()

set(HELLO_TRIANGLE_SHADER_OUT_DIR "${CMAKE_CURRENT_BINARY_DIR}/shaders")
set(HELLO_TRIANGLE_VERT_SRC "${CMAKE_CURRENT_SOURCE_DIR}/shaders/hello-triangle.vert")
set(HELLO_TRIANGLE_FRAG_SRC "${CMAKE_CURRENT_SOURCE_DIR}/shaders/hello-triangle.frag")
set(HELLO_TRIANGLE_VERT_SPV "${HELLO_TRIANGLE_SHADER_OUT_DIR}/hello-triangle.vert.spv")
set(HELLO_TRIANGLE_FRAG_SPV "${HELLO_TRIANGLE_SHADER_OUT_DIR}/hello-triangle.frag.spv")

add_custom_command(
  OUTPUT "${HELLO_TRIANGLE_VERT_SPV}"
  COMMAND ${CMAKE_COMMAND} -E make_directory "${HELLO_TRIANGLE_SHADER_OUT_DIR}"
  COMMAND "${GLSLC_CMD}" "${HELLO_TRIANGLE_VERT_SRC}" -o "${HELLO_TRIANGLE_VERT_SPV}"
  DEPENDS "${HELLO_TRIANGLE_VERT_SRC}"
  COMMENT "Compiling hello-triangle.vert to SPIR-V"
)

add_custom_command(
  OUTPUT "${HELLO_TRIANGLE_FRAG_SPV}"
  COMMAND ${CMAKE_COMMAND} -E make_directory "${HELLO_TRIANGLE_SHADER_OUT_DIR}"
  COMMAND "${GLSLC_CMD}" "${HELLO_TRIANGLE_FRAG_SRC}" -o "${HELLO_TRIANGLE_FRAG_SPV}"
  DEPENDS "${HELLO_TRIANGLE_FRAG_SRC}"
  COMMENT "Compiling hello-triangle.frag to SPIR-V"
)

add_custom_target(hello-triangle-shaders
  DEPENDS "${HELLO_TRIANGLE_VERT_SPV}" "${HELLO_TRIANGLE_FRAG_SPV}"
)

add_executable(hello-triangle hello-triangle.cpp)
add_dependencies(hello-triangle hello-triangle-shaders)
target_link_libraries(hello-triangle Vulkan::Vulkan X11::X11)
target_compile_definitions(hello-triangle PRIVATE
  HELLO_TRIANGLE_SHADER_DIR="${HELLO_TRIANGLE_SHADER_OUT_DIR}"
)

add_executable(hello-triangle-transparent hello-triangle-transparent.cpp)
add_dependencies(hello-triangle-transparent hello-triangle-shaders)
target_link_libraries(hello-triangle-transparent Vulkan::Vulkan X11::X11)
target_compile_definitions(hello-triangle-transparent PRIVATE
  HELLO_TRIANGLE_SHADER_DIR="${HELLO_TRIANGLE_SHADER_OUT_DIR}"
)
# target_link_libraries(hello0 basics)
