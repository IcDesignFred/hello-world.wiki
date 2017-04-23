# 目录是手动管理的正规目录时	****


    grammar Plus;

    expr: INT
	| list
	;

    list: '(' '+' expr expr ')'
    ;

    INT: [0-9]
    ;
    