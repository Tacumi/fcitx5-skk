configure_file(testdir.h.in ${CMAKE_CURRENT_BINARY_DIR}/testdir.h @ONLY)

# Set up the minimal fcitx data directory layout expected by the test.
file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/skk")
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/skk/dictionary_list"
    "type=file,file=${CMAKE_CURRENT_BINARY_DIR}/skk/user.dict,mode=readwrite,encoding=UTF-8\n")
add_custom_target(copy-test-data
    COMMAND ${CMAKE_COMMAND} -E make_directory ${CMAKE_CURRENT_BINARY_DIR}/addon
    COMMAND ${CMAKE_COMMAND} -E make_directory ${CMAKE_CURRENT_BINARY_DIR}/inputmethod
    COMMAND ${CMAKE_COMMAND} -E copy ${PROJECT_BINARY_DIR}/src/skk-addon.conf ${CMAKE_CURRENT_BINARY_DIR}/addon/skk.conf
    COMMAND ${CMAKE_COMMAND} -E copy ${PROJECT_BINARY_DIR}/src/skk.conf ${CMAKE_CURRENT_BINARY_DIR}/inputmethod/skk.conf
    DEPENDS skk-addon.conf.in-fmt skk.conf.in-fmt)

include_directories(${CMAKE_CURRENT_BINARY_DIR})
add_executable(testskk testskk.cpp)
target_link_libraries(testskk Fcitx5::Core Fcitx5::Module::TestFrontend Fcitx5::Module::Clipboard)
add_dependencies(testskk skk copy-test-data)
add_test(NAME testskk COMMAND testskk)
