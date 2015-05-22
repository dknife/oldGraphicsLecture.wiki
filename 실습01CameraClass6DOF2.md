[[그래픽스 강의 페이지로 돌아가기|https://github.com/dknife/oldGraphicsLecture/wiki]]

![logoImage](https://github.com/dknife/oldGraphicsLecture/blob/master/images/Ex2CameraClass.jpg)

GitHub에서 소스 보기 -> [Source at GitHub](https://github.com/dknife/oldGraphicsLecture/tree/master/sources/L02CameraClass)

Camera.h
```c++
#ifndef __CAMERA_H__YMK
#define __CAMERA_H__YMK

#ifdef __APPLE__
#include <OpenGL/gl.h>
#include <OpenGL/glu.h>
#include <GLUT/glut.h>
#else
#ifdef _WIN32
#include <windows.h>
#endif
#include <GL/gl.h>
#include <GL/glu.h>
#include <GL/glut.h>
#endif
#include <math.h>

class CGLCamera {
    // location of camera
    float eye[3];       // camera의 위치
    
    // three important vectors (axes)
    float view[3];     // 시선 벡터
    float up[3];        // 상향 벡터
    float right[3];     // 카메라의 우측 방향 벡터 ( view X up )
    
public:
    CGLCamera();
    
    void SetCamera(     // gluLookAt 처럼 카메라 설정 가능
                   float ex, float ey, float ez,
                   float tx, float ty, float tz,
                   float ux, float uy, float uz);  // view, up, right 계산되어 저장
    
    void ApplyCamera(void);   // 현재 카메라 상태를 오픈지엘로 넘김
    
    void MoveForward(float d);  // MoveBackward??? MoveForward(-alpha)
    void MoveUp(float d);
    void MoveRight(float d);  // 3-DoF으로 이동 가능
    
    void RotateHead  (float angle); // up 벡터를 축으로 angle 회전
    void RotateRoll  (float angle);  // view 벡터를 축으로 angle 회전
    void RotatePitch (float angle); //  right 벡터를 축으로 angle 회전
    
    
    // 보조적인 벡터 연산
private:
    void setVec(float *v, float x, float y, float z);  // v에 (x,y,z) 설정
    void normalize(float *vec3f);  // 특정 벡터 vec3f를 정규화
    void crossProduct(float *v1, float *v2, float *res); // 외적 계산
    
    void Rotate(float *axis, float angleRadian, float *v, float *res); 
    // v를 axis중심으로 angleRadian만큼 회전하여 res에 저장
};

#endif
```

Camera.cpp
```c++
#include "Camera.h"

CGLCamera::CGLCamera() {
    eye[0]=0;eye[1]=0;eye[2]=1;
    
    view[0]=0;view[1]=0;view[2]=-1;
    
    up[0]=0;up[1]=1;up[2]=0;
    
    right[0]=1;right[1]=0;right[2]=0;
}



void CGLCamera::SetCamera(
                          float ex, float ey, float ez,  // eye
                          float tx, float ty, float tz,  // target
                          float ux, float uy, float uz)  // up
{
    eye[0]=ex;eye[1]=ey;eye[2]=ez;
    
    up[0]=ux;up[1]=uy;up[2]=uz;
    view[0]=tx-ex;view[1]=ty-ey;view[2]=tz-ez;
    normalize(view);
    crossProduct(view, up, right);
    normalize(right);
    crossProduct(right, view, up);
    normalize(up);
}

void CGLCamera::ApplyCamera(void)
{
    gluLookAt(
              eye[0], eye[1], eye[2],
              eye[0]+view[0], eye[1]+view[1], eye[2]+view[2],
              up[0], up[1], up[2]);
    
}

void CGLCamera::MoveForward(float d)
{
    for(int i=0;i<3;i++) eye[i] += view[i]*d;
}

void CGLCamera::MoveRight(float d)
{
    for(int i=0;i<3;i++) eye[i] += right[i]*d;
}

void CGLCamera::MoveUp(float d)
{
    for(int i=0;i<3;i++) eye[i] += up[i]*d;
}

void CGLCamera::RotateHead  (float angle) {
    float temp[3];
    Rotate(up, angle, view, temp);
    setVec(view, temp[0], temp[1], temp[2]);
    Rotate(up, angle, right, temp);
    setVec(right, temp[0], temp[1], temp[2]);
}

void CGLCamera::RotateRoll  (float angle) {
    float temp[3];
    Rotate(view, angle, up, temp);
    setVec(up, temp[0], temp[1], temp[2]);
    Rotate(view, angle, right, temp);
    setVec(right, temp[0], temp[1], temp[2]);
}

void CGLCamera::RotatePitch  (float angle) {
    float temp[3];
    Rotate(right, angle, up, temp);
    setVec(up, temp[0], temp[1], temp[2]);
    Rotate(right, angle, view, temp);
    setVec(view, temp[0], temp[1], temp[2]);
}
/*
	void MoveUp(float d);
	
	
	void RotateRoll  (float angle);
	void RotatePitch (float angle);
 
 */


// private mathods

void CGLCamera::setVec(float *v, float x, float y, float z)
{
    v[0] = x; v[1] = y; v[2] = z;
}

void CGLCamera::normalize(float *v)
{
    // length of the vector
    float len = sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2]);
    
    // actual normalization
    v[0] /= len; v[1] /= len; v[2] /= len;
}
void CGLCamera::crossProduct(float *v1, float *v2, float *res)
{
    res[0] = v1[1]*v2[2]-v1[2]*v2[1];
    res[1] = v1[2]*v2[0]-v1[0]*v2[2];
    res[2] = v1[0]*v2[1]-v1[1]*v2[0];
}

void CGLCamera::Rotate(float *axis, float angleRadian, float *v, float *res)
{
    normalize(axis);
    float w = cos(angleRadian/2.0);  // scalar part
    
    float s = sin(angleRadian/2.0);    // vector part
    float x = s*axis[0];
    float y = s*axis[1];
    float z = s*axis[2];
    
    float m00 = 1-2*y*y-2*z*z;
    float m01 = 2*x*y-2*w*z;
    float m02 = 2*x*z+2*w*y;
    float m10 = 2*x*y+2*w*z;
    float m11 = 1-2*x*x-2*z*z;
    float m12 = 2*y*z-2*w*x;
    float m20 = 2*x*z-2*w*y;
    float m21 = 2*y*z+2*w*x;
    float m22 = 1-2*x*x-2*y*y;
    
    res[0] = m00*v[0]+m01*v[1]+m02*v[2];
    res[1] = m10*v[0]+m11*v[1]+m12*v[2];
    res[2] = m20*v[0]+m21*v[1]+m22*v[2];
}
```

main.cpp
```c++
#ifdef __APPLE__
#include <OpenGL/gl.h>
#include <OpenGL/glu.h>
#include <GLUT/glut.h>
#else
#ifdef _WIN32
#include <windows.h>
#endif
#include <GL/gl.h>
#include <GL/glu.h>
#include <GL/glut.h>
#endif
#include "Camera.h"
CGLCamera myCamera;

float zoom = 1.0;
float aspRatio = 1.0;

void DrawAxis(float a, float b, float c)
{
    glLineWidth(5);
    glBegin(GL_LINES);
    glColor3f(a,b,c);
    glVertex3f(0,0,0);
    glVertex3f(a,b,c);
    glEnd();
}

void DrawAxes(void) {
    DrawAxis(1,0,0); // x 축
    DrawAxis(0,1,0); // y 축
    DrawAxis(0,0,1); // z 축
}


void init(void) {
    glClearColor(0.0, 0.0, 0.0, 0.0);
    myCamera.SetCamera(-1,0.0,1, 0,0,0, 0,1,0 );
}

void ResetProjection(float aspRatio) {
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    // orthographic camera
    // glOrtho(-aspRatio*zoom, aspRatio*zoom, -1*zoom, 1*zoom, 0.1, 100);
    
    // perspective camera
    gluPerspective(60 /* degree */ , aspRatio, 0.1, 100);
}
// reshape callback
void reshape(int w, int h) {
    aspRatio = float(w)/float(h);
    glViewport(0,0,w,h);
    ResetProjection(aspRatio);
    glutPostRedisplay();
}

void DrawSphereAt(float x, float y, float z) {
    glPushMatrix();
    glTranslatef(x,y,z);
    glutWireSphere(0.1, 15, 15);
    glPopMatrix();
}
void DrawScene(void) {
    DrawAxes();
    DrawSphereAt (0,       0,     0);
    DrawSphereAt (0.5,    0,      0);
    DrawSphereAt (-0.5,   0,      0);
    DrawSphereAt (0,      0.5,    0);
    DrawSphereAt (0,     -0.5,     0);
    DrawSphereAt (0,        0,     -0.5);
    DrawSphereAt (0,       0,      0.5);
}
// display callback
void display(void) {
    
    glClear(GL_COLOR_BUFFER_BIT);
    
    glMatrixMode(GL_MODELVIEW);
    glLoadIdentity();
    myCamera.ApplyCamera();
    
    DrawScene();
    
    
    glutSwapBuffers();
}

void keyboard(unsigned char c, int x, int y)
{
    switch(c) {
        case 27: exit(0);
        case 'z': zoom *= 1.1; ResetProjection(aspRatio); break;
        case 'Z': zoom *= 0.9; ResetProjection(aspRatio); break;
        case 'w': myCamera.MoveForward(0.1); break;
        case 's': myCamera.MoveForward(-0.1); break;
        case 'a': myCamera.MoveRight(-0.1); break;
        case 'd': myCamera.MoveRight(0.1); break;
        case 'q': myCamera.MoveUp(0.1); break;
        case 'e': myCamera.MoveUp(-0.1); break;
        case 'j': myCamera.RotateHead(0.1); break;
        case 'l': myCamera.RotateHead(-0.1); break;
        case 'i': myCamera.RotatePitch(0.1); break;
        case 'k': myCamera.RotatePitch(-0.1); break;
        case 'u': myCamera.RotateRoll(-0.1); break;
        case 'o': myCamera.RotateRoll(0.1); break;
    }
    
    glutPostRedisplay();
}

int main(int argc, char **argv) {
    
    // glut를 이용한 window 생성 ///////////////////
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE|GLUT_DEPTH|GLUT_RGBA);
    glutInitWindowSize(250, 250);
    glutInitWindowPosition(100,100);
    glutCreateWindow("아! 나는 그래픽스가 싫어요");
    
    
    init(); // 초기화
    
    // 콜백 함수 등록 
    glutDisplayFunc(display);
    glutReshapeFunc(reshape);
    glutKeyboardFunc(keyboard);
    
    // keyboard, mouse, idle 등의 콜백 함수도 등록 가능
    glutMainLoop(); // 무한루프
    return 0;
}
```