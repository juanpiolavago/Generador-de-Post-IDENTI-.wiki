using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Identi_Post_Creador
{
    public partial class LASZChile2_es_un_bastardo : Form
    {
        public LASZChile2_es_un_bastardo()
        {
            InitializeComponent();
        }

        private void textBox1_TextChanged(object sender, EventArgs e)
        {
            //Titulo
        }

        private void textBox2_TextChanged(object sender, EventArgs e)
        {
            //No Existente
        }

        private void textBox3_TextChanged(object sender, EventArgs e)
        {
            //No Existente
        }

        private void textBox4_TextChanged(object sender, EventArgs e)
        {
            //Imagen 1
        }

        private void textBox5_TextChanged(object sender, EventArgs e)
        {
            //Imagen 2
        }

        private void textBox6_TextChanged(object sender, EventArgs e)
        {
            //Imagen 3
        }

        private void textBox7_TextChanged(object sender, EventArgs e)
        {
            //Descargar
        }

        private void button1_Click(object sender, EventArgs e)
        {
            String titulo;
            titulo = Convert.ToString(textBox1.Text);
            String info;
            info = Convert.ToString(richTextBox1.Text);
            String tecn;
            tecn = Convert.ToString(richTextBox2.Text);
            String im1;
            im1 = Convert.ToString(textBox4.Text);
            String im2;
            im2 = Convert.ToString(textBox5.Text);
            String im3;
            im3 = Convert.ToString(textBox6.Text);
            String down;
            down = Convert.ToString(textBox7.Text);
            String imgp;
            imgp = Convert.ToString(pija.Text);
            String vo;
            vo = Convert.ToString(roxas.Text);
            String a, b;
            a = Convert.ToString("[links]");
            b = Convert.ToString("[/links]");
            String c, d;
            c = Convert.ToString("[JD]");
            d = Convert.ToString("[/JD]");
            String link = " ";
            if (radioButton1.Checked); //RadioButton Links 
            {
                link = a + down + b;
            }
            if (radioButton2.Checked); //RadioButton JD 
            {
                link = c + down + d;
            }
         
           
            //Variables ya Declaradas, se Procede a Generar el codigo del TXT

            using (System.IO.StreamWriter escritor = new System.IO.StreamWriter(@"Post_Code.txt")) //Ruta en la Cual se Genera el TXT
            {

                escritor.WriteLine("[center][b][color=#244061][size=5]" + titulo + "[/size][/color][/b][/center]");
                escritor.WriteLine("[center][img]http://www.identi.li/imgpost/Separadori.png[/img][/center]");
                escritor.WriteLine("[center][img]" + imgp + "[/img][/center]");
                escritor.WriteLine("[center][font=Impact][size=5][b]Ficha Tecnica[/b][/size][/font][/center]");
                escritor.WriteLine("[center]" + tecn + "[/center]");
                escritor.WriteLine("[center][img]https://www.identi.li/imgpost/megavi.png[/img][/center]");
                escritor.WriteLine("[center][youtube]" + vo + "[/youtube][/center]");
                escritor.WriteLine("[center][img]http://www.identi.li/imgpost/info1.png[/img][/center]");
                escritor.WriteLine("[center]" + info + "[/center]");
                escritor.WriteLine("[center][img]http://www.identi.li/imgpost/images1.png[/img][/center]");
                escritor.WriteLine("[center][img]" + im1 + "[/img][/center]");
                escritor.WriteLine("[center][img]" + im2 + "[/img][/center]");
                escritor.WriteLine("[center][img]" + im3 + "[/img][/center]");
                escritor.WriteLine("[center][img]http://www.identi.li/imgpost/links1.png[/img][/center]");
                escritor.WriteLine("[center]" + link + "[/center]");

                //Al Haber Generado el TXT nos Notificara
                MessageBox.Show("Su Post Ya Ha Sido Generado", "Identi Post Creator",
MessageBoxButtons.OKCancel, MessageBoxIcon.Asterisk);

            }
        }

        private void LASZChile2_es_un_bastardo_Load(object sender, EventArgs e)
        {

        }

        private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
        {

        }

        private void richTextBox1_TextChanged(object sender, EventArgs e)
        {
            //Informacion
        }

        private void richTextBox2_TextChanged(object sender, EventArgs e)
        {
            //Ficha Tecnica
        }

        private void radioButton1_CheckedChanged(object sender, EventArgs e)
        {
            
            //Links
        }

        private void radioButton2_CheckedChanged(object sender, EventArgs e)
        {
            //JD
        }

        private void textBox2_TextChanged_1(object sender, EventArgs e)
        {
            //VideoOnline
        }

        private void label6_Click(object sender, EventArgs e)
        {

        }
    }
}

