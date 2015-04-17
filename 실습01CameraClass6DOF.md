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
    float eye[3];
    float view[3];
    float up[3];
    float right[3];
    
public:
    CGLCamera();
    void SetCamera(
                   float ex, float ey, float ez,
                   float tx, float ty, float tz,
                   float ux, float uy, float uz);
    
    void ApplyCamera(void);
    
    void MoveForward(float d);
    void MoveUp(float d);
    void MoveRight(float d);
    void RotateHead  (float angle);
    void RotateRoll  (float angle);
    void RotatePitch (float angle);
    
    void setVec(float *v, float x, float y, float z);
    void normalize(float *vec3f);
    void crossProduct(float *v1, float *v2, float *res);
    void Rotate(float *axis, float angleRadian, float *v, float *res);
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
                          float ex, float ey, float ez,
                          float tx, float ty, float tz,
                          float ux, float uy, float uz) {
    
    eye[0]=ex; eye[1]=ey; eye[2]=ez;
    setVec(view, tx-ex, ty-ey, tz-ez);
    normalize(view);
    setVec(up, ux, uy, uz);
    crossProduct(view,up,right);
    normalize(right);
    crossProduct(right,view,up);
}

void CGLCamera::ApplyCamera(void) {
    gluLookAt(eye[0],eye[1],eye[2],
              eye[0]+view[0], eye[1]+view[1], eye[2]+view[2],
              up[0], up[1], up[2]);
}

void CGLCamera::MoveForward (float d) {
    eye[0] += view[0]*d;
    eye[1] += view[1]*d;
    eye[2] += view[2]*d;
}
void CGLCamera::MoveUp(float d) {
    eye[0] += up[0]*d;
    eye[1] += up[1]*d;
    eye[2] += up[2]*d;
}

void CGLCamera::MoveRight(float d) {
    eye[0] += right[0]*d;
    eye[1] += right[1]*d;
    eye[2] += right[2]*d;
}

void CGLCamera::RotateHead  (float angle) {
    float temp[3];
    Rotate(up, angle, view, temp);
    normalize(temp);
    setVec(view, temp[0], temp[1], temp[2]);
    crossProduct(view,up,right);
}

void CGLCamera::RotateRoll  (float angle) {
    float temp[3];
    Rotate(view, angle, right, temp);
    normalize(temp);
    setVec(right, temp[0], temp[1], temp[2]);
    crossProduct(right,view,up);
}

void CGLCamera::RotatePitch  (float angle) {
    float temp[3];
    Rotate(right, angle, view, temp);
    normalize(temp);
    setVec(view, temp[0], temp[1], temp[2]);
    crossProduct(right,view,up);
    
}

void CGLCamera::setVec(float *v, float x, float y, float z) {
    v[0]=x; v[1]=y; v[2]=z;
}

void CGLCamera::normalize(float *vec3f) {
    float d=(vec3f[0]*vec3f[0]+vec3f[1]*vec3f[1]+vec3f[2]*vec3f[2]);
    for(int i=0;i<3;i++) vec3f[i]/=d;
}

void CGLCamera::crossProduct(float *v1, float *v2, float *res) {
    res[0] = v1[1]*v2[2]-v1[2]*v2[1];
    res[1] = v1[2]*v2[0]-v1[0]*v2[2];
    res[2] = v1[0]*v2[1]-v1[1]*v2[0];
}

void CGLCamera::Rotate(float *axis, float angleRadian, float *v, float *res) {
    normalize(axis);
    float w = cos(angleRadian/2.0);
    
    float s = sin(angleRadian/2.0);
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
#include <math.h>

#include "Camera.h"
#include <stdio.h>

CGLCamera myCamera;

int W, H;
float asp=1.0;
int px=-1, py=-1;

void init(void) {
    glClearColor(0.8, 0.9, 0.9, 0.0);
    glEnable(GL_DEPTH_TEST);
    myCamera.SetCamera(1,0,1, 0,0,0, 0,1,0);
}

void reshape(int w, int h) {
    asp = float(w)/float(h);
    W = w; H = h;
}


void DrawAxes(void) {
    glBegin(GL_LINES);
    glColor3f(1,0,0);
    glVertex3f(0,0,0);	glVertex3f(1,0,0);
    glColor3f(0,0.5,0);
    glVertex3f(0,0,0);	glVertex3f(0,1,0);
    glColor3f(0,0,1);
    glVertex3f(0,0,0);	glVertex3f(0,0,1);
    glEnd();
}

void DrawScene(void) {
    glLineWidth(4);
    DrawAxes();
    
    
    glLineWidth(1);
    
    for(int i=0;i<10;i++) {
        glColor3f(float(i%3)/6.0, 0.5-float(i%5)/10.0, float (i%2)/4.0);
        glTranslatef(0,0,-1);
        glutWireSphere(0.5,120,120);
    }
    
    
}
void display(void) {
    
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    
    // VIEWPORT 1
    glViewport(0,0,W, H);
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    gluPerspective(45, asp, 1, 1000);
    
    glMatrixMode(GL_MODELVIEW);
    glLoadIdentity();
    myCamera.ApplyCamera();
    
    DrawScene();
    
    
    glutSwapBuffers();
}

void keyboard(unsigned char k, int x, int y) {
    switch(k) {
        case 27: exit(0);
        case 'w': case 'W':
            myCamera.MoveForward(0.1);break;
        case 's': case 'S':
            myCamera.MoveForward(-0.1); break;
        case 'a': case 'A':
            myCamera.MoveRight(-0.1);break;
        case 'd': case 'D':
            myCamera.MoveRight(0.1); break;
    }
    glutPostRedisplay();
    
}

void specialKey(int k, int x, int y) {
    switch(k) {
        case GLUT_KEY_UP:	myCamera.RotatePitch(0.01); break;
        case GLUT_KEY_DOWN:	myCamera.RotatePitch(-0.01); break;
        case GLUT_KEY_LEFT:	myCamera.RotateHead(0.01); break;
        case GLUT_KEY_RIGHT:myCamera.RotateHead(-0.01); break;
    }
    glutPostRedisplay();
    
}

int main(int argc, char **argv) {
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE|GLUT_RGBA);
    glutInitWindowSize(250, 250);
    glutInitWindowPosition(100,100);
    glutCreateWindow("신바람 강박사 뷰잉 프로젝트!");
    
    init(); // 초기화
    
    // 콜백 함수 등록 
    glutDisplayFunc(display);
    glutKeyboardFunc(keyboard);
    glutSpecialFunc(specialKey);
    glutReshapeFunc(reshape);
    
    
    glutMainLoop(); // 무한루프
    return 0;
}
```