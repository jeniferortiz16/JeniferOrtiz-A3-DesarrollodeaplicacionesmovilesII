# JeniferOrtiz-A3-DesarrollodeaplicacionesmovilesII

AlertDialog.Builder builder = new AlertDialog.Builder(ViewActivity.this);
                builder.setTitle("¡FELICIDADES!");
                builder.setMessage("¡Has ganado un punto!");
                builder.setPositiveButton("ACEPTAR", (dialog, which) -> { dialog.dismiss();

                });

                builder.setNegativeButton("Cancelar", (dialog, which) -> dialog.dismiss());
                builder.show();
