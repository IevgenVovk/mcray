include_directories(${CMAKE_CURRENT_BINARY_DIR}/../../lib)
include_directories(../../lib)

set(SOURCE_FILES
CmdLine.cpp
CRbeam.cpp
)
add_link_options(-fopenmp)
add_executable(CRbeam ${SOURCE_FILES})
target_link_libraries(CRbeam mcray ${C_LIBRARY} ${GSL_LIBRARY} ${GSLCBLAS_LIBRARY})

install(TARGETS CRbeam DESTINATION bin)
