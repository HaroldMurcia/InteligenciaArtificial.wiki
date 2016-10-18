function J=coste(M)
    N=size(M); N=N(1);
    cx=0;
    for(k=1:N)
        if (sum(M(k,:))) > 1
            cx=cx+sum(M(k,:))-1;
        end
    end
    
    cy=0;
    for(k=1:N)
        if (sum(M(:,k))) > 1
            cy=cy+sum(M(k,:))-1;
        end
    end
    
    cd=0;
    if(cx>1 || cy>1)
        P.x=[];
        P.y=[];
        for(k1=1:N)
            for(k2=1:N)
                if(M(k1,k2))==1
                    P.x=[P.x k1];
                    P.y=[P.y k2];
                end
            end 
        end

        cd=0;
        for(k=1:N)
            for(v=k+1:N)
                m=(P.y(v)-P.y(k))/(P.x(v)-P.x(k));
                if(abs(m)==1)
                    cd=cd+1;
                end
            end
        end
    end

    J=cx+cy+cd;

 

end