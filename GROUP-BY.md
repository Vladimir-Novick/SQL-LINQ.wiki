GROUP BY : 
                 
                SELECT deptno, MIN(sal), MAX(sal)
                      FROM emp WHERE job = ‘CLERK’ 
                      GROUP BY deptno;
HAVING :

                SELECT deptno, MIN(sal), MAX(sal)
                       FROM emp WHERE job = ‘CLERK’ 
                       GROUP BY deptno 
                       HAVING MIN(sal) < 1000;

