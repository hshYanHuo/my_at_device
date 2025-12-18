#导入相关的包，函数或者变量
from building import *
#获得当前的工作目录
cwd = GetCurrentDir()
#获得当前工作目录下的.c文件或者.cpp文件保存到src变量中
src = Glob('*.c') + Glob('*.cpp')
#添加头文件的目录
path = [cwd]

# SIM76X00CE
if GetDepend(['AT_DEVICE_USING_SIM7600CE']):
    path += [cwd + '/class/sim7600ce']
    src += Glob('class/sim7600ce/at_device_sim7600ce.c')
    if GetDepend(['AT_USING_SOCKET']):
        src += Glob('class/sim7600ce/at_socket_sim7600ce.c')
    if GetDepend(['AT_DEVICE_SIM7600CE_SAMPLE']):
        src += Glob('samples/at_sample_sim7600ce.c')

#将.c文件和头文件添加到sim7600ce组中，保存到group对象
group = DefineGroup('sim7600ce', src, depend = ['PKG_USING_AT_DEVICE'], CPPPATH = path)
#返回group对象
Return('group')

