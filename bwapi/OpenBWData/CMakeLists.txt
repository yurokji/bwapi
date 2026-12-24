
option(OPENBW_ENABLE_UI "Enables support for the graphical user interface, requires SDL2")

find_path(OPENBW_DIR bwgame.h
  PATHS
  ENV OPENBW_DIR
)

if (NOT OPENBW_DIR)
  message(FATAL_ERROR "Couldn't find openbw. Specify the path to it with the OPENBW_DIR variable")
endif()

if (OPENBW_ENABLE_UI)
  add_subdirectory(${OPENBW_DIR}/ui openbw_ui)
  add_definitions(-DOPENBW_ENABLE_UI)
endif()

include_directories(
  ../Util/Source
  ../BWAPI/openbw
  ../BWAPI/Source
  ${OPENBW_DIR}
)

if (OPENBWAPI_BUILD_STATIC_LIBS)
  add_library(OpenBWData STATIC
    BW/BWData.cpp
  )
else()
  add_library(OpenBWData SHARED
    BW/BWData.cpp
  )
endif()

set_property(TARGET OpenBWData PROPERTY POSITION_INDEPENDENT_CODE ON)
set_property(TARGET OpenBWData PROPERTY WINDOWS_EXPORT_ALL_SYMBOLS ON)

if (OPENBW_ENABLE_UI)
  target_link_libraries(OpenBWData openbw_ui)
  set(OVERLAY_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../overlay")
  if (EXISTS "${OVERLAY_DIR}/play_commands.h")
    target_compile_definitions(OpenBWData PRIVATE BW_PATHING_PLAY_UI)
    target_include_directories(OpenBWData PRIVATE ${OVERLAY_DIR} ${OPENBW_DIR}/ui)
    target_sources(OpenBWData PRIVATE ${OVERLAY_DIR}/play_commands.cpp)
  endif()
endif()

if (NOT WIN32)
  set(THREADS_PREFER_PTHREAD_FLAG ON)
endif()
find_package(Threads REQUIRED)
target_link_libraries(OpenBWData Threads::Threads)

if (WIN32)
  target_link_libraries(OpenBWData "ws2_32;mswsock")
  target_link_libraries(OpenBWData gdi32)
endif()

install(TARGETS OpenBWData
  RUNTIME DESTINATION bin
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib
)
